# RPC

`selenite.rpc` is a JSON-RPC 2.0 client and server over HTTP.\
It uses the runtime, the shared error table, and the coroutine await pattern.

## Server

```text
selenite.rpc.serve([host,] port [, options]) -> server
```

`host` defaults to `127.0.0.1`, `0.0.0.0` binds a wildcard, an interface address binds that interface, and a `port` of `0` selects an ephemeral port reported by `server:port()`.\
`serve` binds and starts before it returns.

```lua
local server = selenite.rpc.serve({ host = "127.0.0.1", port = 9000 })
```

- The server accepts JSON-RPC POST on one exact path and runs on the shared HTTP server core.
- Requests run as runtime coroutine tasks on the owner thread while other requests and connections continue during awaits.
- Request bodies are limited at the transport layer, and oversized bodies return `413`.
- Batch items execute sequentially in request order as tasks, notifications skip the response entry, and a notifications-only batch returns `204` after all tasks settle.
- TLS uses the shared `asio::ssl` server context with `cert_pem` and `key_pem`, and TLS clients negotiating ALPN `h2` use HTTP/2 when built in.

### Server options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `methods` | table | empty | Method to handler map |
| `path` | string | `/` | HTTP path for JSON-RPC POST |
| `max_body_bytes` | integer | 1048576 | Transport body limit, larger returns `413` |
| `handler_timeout_ms` | integer | 30000 | Handler deadline, cancels task and returns `504` before response start |
| `expose_errors` | boolean | false | Include handler error text in `data` for unexpected failures |
| `tls` | boolean | false | Serve HTTPS through the shared Asio TLS server |
| `cert_pem` | string | nil | Inline PEM certificate chain |
| `key_pem` | string | nil | Inline PEM private key |
| `io_workers` | string or integer | `"1"` | I/O worker count, `0` for inline I/O, `"auto"`, or an integer capped by runtime `io_threads` |

- Any other path returns `404 not found`.
- `io_workers = 0` runs the server inline on the owner thread and switches an idle online runtime to inline `io_threads = 0`.
- `io_workers = "auto"` resolves from the runtime CPU budget and is capped by the runtime `io_threads`.
  - A one-core CPU budget selects inline mode.
- An integer above the runtime `io_threads` returns `nil, "io_workers_unavailable"`.
- Explicit positive `io_workers` on an inline runtime returns `nil, "io_workers_unavailable"`.
- Omitting `io_workers` selects `0` on an inline runtime and `1` otherwise.
- Invalid values return `nil, "invalid_argument"`.
- Calls on the same fixed host and port in the same runtime return the existing server userdata instead of attempting a second bind.
  - `port = 0` creates a distinct server on each call.
  - Closing the server or collecting its userdata releases the endpoint for reuse.
- Setting `tls`, `cert_pem`, or `key_pem` enables HTTPS, which requires both PEM values and TLS support.
- `handler_timeout_ms` cancels the active task, returns `504` before a response starts and closes after, and an RPC client reports `code = "rpc_error"`, `cause = "http_error"`, and `message = "http status 504"`.

### Handlers

```text
fn(params [, ctx]) -> result | nil, err
```

- `params` is the decoded JSON value or `nil` when absent, and `ctx` has `method`, `id`, `headers`, and `peer = { host, port }`.
- A normal return becomes the JSON-RPC `result`, and `nil, err` becomes an error.
  - A string `err` is the message, and a table uses `code`, `message`, and `data`.
- A raised error becomes `-32603` with message `internal error`, and an unencodable result becomes `-32603` with a generic message, with error text in `data` only when `expose_errors = true`.
- Handlers run as runtime coroutine tasks on the owner thread and may call `:await()` on outbound HTTP, RPC, MQTT, NATS, Redis, promises, and other awaitable handles.
  - A synchronous handler that never yields works unchanged.
- Notification handlers run as tasks, and the HTTP response settles after the task finishes.
- Client disconnect, handler timeout, and server shutdown cancel the active task and release request data.

Handler `err.code` mapping:

| Handler code | JSON-RPC code |
| --- | --- |
| `rpc_invalid_params` or `invalid_argument` | `-32602` |
| `rpc_method_not_found` | `-32601` |
| `rpc_server_error` | `-32000` |
| numeric value | used as-is |
| anything else | `-32603` |

### Server methods

```text
server:method(name, fn) -> server
server:close() -> boolean
server:stop() -> boolean
server:port() -> integer
server:host() -> string
server:id() -> integer
server:is_running() -> boolean
server:io_workers() -> integer
```

`method` registers or replaces a handler and returns the server, `close` and `stop` are aliases, and `io_workers()` returns the effective worker count.\
Passing `nil` or `false` as the handler in `method(name, nil | false)` removes the method, and later calls return `-32601` method not found.

### Example

```lua
local server = selenite.rpc.serve("127.0.0.1", 9000, {
    methods = {
        ["math.add"] = function(params)
            return params[1] + params[2]
        end,
        ["orders.lookup"] = function(params)
            local request = selenite.http.get("http://127.0.0.1:8080/orders/" .. params.id)
            local response, err = request:await()
            if err then
                return nil, { code = "rpc_server_error", message = "upstream failed", data = err }
            end
            return selenite.codecs.json.decode(response.body)
        end,
    },
})
```

## Client

```text
selenite.rpc.client(url [, options]) -> client
```

`url` uses `http` or `https`, the scheme selects TLS, and `https` without TLS returns `nil, "tls_unavailable"`.

### Client options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `headers` | table | empty | Extra HTTP headers on every call |
| `timeout_ms` | integer | 30000 | Connect timeout and transfer idle timeout |
| `verify_tls` | boolean | true | Verify the peer certificate for `https` |
| `http_version` | string | `auto` | `auto`, `1.0`, `1.1`, `2` over TLS, `2-prior-knowledge` for cleartext h2c, or `3` |
| `proxy` | string | empty | Proxy URL, empty disables proxy use including environment proxies |
| `ca_pem` | string | nil | Inline PEM CA bundle for `https` verification |
| `max_response_bytes` | integer | 8388608 | Reject larger responses with `cause = "response_too_large"` |

### Client methods

```text
client:call(method, params [, options]) -> call
client:batch(requests [, options]) -> call
client:notify(method [, params] [, options]) -> boolean
client:close() -> boolean
client:stop() -> boolean
client:id() -> integer
client:is_open() -> boolean
```

`call` takes a method name and a Lua table that encodes to JSON, and `close` and `stop` are aliases.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `timeout_ms` | integer | client timeout | Per-call timeout override |
| `headers` | table | none | Extra headers, same-named client headers are replaced |
| `max_response_bytes` | integer | client cap | Per-call response cap override |

### Call handle

```text
call:await() -> result, err
call:on_response(fn) -> call
call:on_error(fn) -> call
call:cancel() -> boolean
call:close() -> boolean
call:id() -> integer
```

- `await()` yields the current coroutine until the call settles, and is driven with `selenite.util.await`.
- `on_response(fn)` receives the decoded JSON result and `on_error(fn)` receives the error table.
- Passing `nil` or `false` to `on_response` or `on_error` clears that callback.
- `cancel()` and `close()` are aliases, and settled calls close automatically, so `cancel()` after `await()` returns `false` and only aborts early.

### Batch

- `client:batch(requests [, options]) -> call` takes an array of tables with `method` and optional `params`.
- The call handle settles with the decoded batch response array in server response order.
- Options are `timeout_ms` and `headers`, the response cap comes from the client, batches cap at 1024 entries, and an empty batch returns `nil, "invalid_argument"`.

### Notification

- `client:notify(method [, params] [, options]) -> boolean` sends a JSON-RPC request without an `id`, queues it on the shared HTTP client worker, and returns `true`.
- There is no response or result handle, and options are `timeout_ms` and `headers`.

### Example

```lua
local client = selenite.rpc.client("http://127.0.0.1:9000/", { timeout_ms = 2000 })

local result, err = selenite.util.await(function()
    local call = client:call("math.add", { 1, 2 })
    return call:await()
end, 5.0)

print(result or err.message)
```

## Wire format

Standard JSON-RPC 2.0 envelopes:

```json
{"jsonrpc":"2.0","id":7,"method":"math.add","params":[1,2]}
{"jsonrpc":"2.0","id":7,"result":3}
{"jsonrpc":"2.0","id":7,"error":{"code":-32602,"message":"invalid params","data":null}}
```

- Lua tables encode as JSON arrays with contiguous integer keys `1..n`, and as objects otherwise.
- An empty table encodes as an empty object.
- The server accepts a single object or a batch array.
- A request without an `id` is a notification and produces no response entry.

## Errors

A JSON-RPC error uses the numeric code in `err.code` with `message`, optional `data`, `module = "rpc"`, and `handle`.\
A transport failure uses `code = "rpc_error"`, `message`, `cause`, `module = "rpc"`, and `handle`.\
Transport failure `cause` values include `connect_error`, `timeout`, `tls_unavailable`, `tls_error`, `dns_error`, `connection_closed`, `http_error`, and `response_too_large`.

| Code | Meaning |
| --- | --- |
| `-32602` | Invalid params |
| `-32601` | Method not found |
| `-32000` | Server error |
| `-32603` | Internal error, handler exception, or unencodable result |
| `-32700` | Malformed JSON or invalid UTF-8 request body |
| `rpc_error` | Transport failure with finer `err.cause` |
| `io_workers_unavailable` | Server `io_workers` exceeds the runtime `io_threads` or inline mode cannot be enabled |
| `invalid_argument` | Invalid server option or `io_workers` value |

## Security limits

- The server binds to `127.0.0.1` unless an explicit host is supplied.
- `max_body_bytes` defaults to 1 MiB and is enforced by the shared HTTP transport before buffering, with HTTP `413`.
- `max_response_bytes` defaults to 8 MiB on the client for calls and batches.
- Uncaught handler errors return `-32603` with a generic message and no `data` unless `expose_errors = true`.
- Batches cap at 1024 entries on client and server.
- Malformed JSON and invalid UTF-8 request bodies return `-32700`.
- Body size is checked before parsing when `max_body_bytes` is enabled.

## Threading and limits

- Server handlers run as tasks inside `selenite.runtime()` and may use `:await()`, while a handler that blocks without yielding stalls the runtime.
- Handler timeout, client disconnect, and server shutdown cancel the active task and release request data.
- Client calls reuse shared HTTP client connections, and `cancel` stops the transfer.
- Streaming results and JSON-RPC over WebSocket are not implemented, and gRPC is not part of the module.

## See also

- [HTTP](HTTP) for the underlying transport.
- [Runtime](Runtime) for the queue model.
