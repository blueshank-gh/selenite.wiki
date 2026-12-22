# WebSocket

`selenite.ws` provides an RFC 6455 WebSocket client and standalone server.\
An HTTP server can also expose WebSocket upgrade routes through `server:ws(path, handlers)`.\
TLS is selected from the URL scheme: `ws` is plaintext, `wss` requires a build with TLS.

## Client

```text
selenite.ws.connect(url [, options]) -> socket
```

`wss` in a build without TLS returns `nil, "tls_unavailable"`.

### Client options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `headers` | table | empty | Extra handshake headers |
| `subprotocols` | table | empty | Ordered `Sec-WebSocket-Protocol` list |
| `timeout_ms` | integer | 30000 | Connection, TLS handshake, and upgrade timeout |
| `max_message` | integer | 0 | Reject larger messages when positive, `0` uses the 64 MiB cap |
| `send_queue_capacity` | integer | 256 | Outbound frame queue capacity before `queue_full` |
| `verify_tls` | boolean | true | Verify peer certificate and host name for `wss` |
| `compression` | boolean | false | Negotiate `permessage-deflate` when zlib is built |
| `compression_min_bytes` | integer | 256 | Minimum outbound message size for compression, `0` compresses all, negative uses the default |
| `heartbeat_interval_ms` | integer | 0 | Ping interval, `0` disables heartbeat checks |
| `heartbeat_timeout_ms` | integer | 10000 | Pong wait before `heartbeat_timeout` |
| `reconnect` | boolean | false | Reconnect after an unexpected drop once connected |
| `reconnect_delay_ms` | integer | 250 | Exponential backoff base delay |
| `max_reconnect_attempts` | integer | 0 | Attempt limit, `0` means no limit |
| `reconnect_jitter_ms` | integer | 0 | Random jitter per reconnect delay |
| `server_name` | string | URL host | SNI and certificate host name override for `wss` |
| `ca_pem` | string | nil | Inline PEM CA bundle for `wss`, overrides system trust when verifying |
| `cert_pem` | string | nil | Inline PEM client certificate chain for `wss` |
| `key_pem` | string | nil | Inline PEM client private key for `wss` |
| `on_open` | function | nil | Called with `(self)` after the initial handshake |
| `on_message` | function | nil | Called with `(self, data, binary)` |
| `on_disconnect` | function | nil | Called with `(self)` when an unexpected drop schedules a reconnect |
| `on_reconnect` | function | nil | Called with `(self)` after a reconnect handshake |
| `on_close` | function | nil | Called with `(self)` on the final close |
| `on_error` | function | nil | Called with `(self, err)` |

### Client notes

- `subprotocols` is ordered. The client rejects a selection that was never offered.
- `wss` with `verify_tls = true` verifies the certificate chain and host name.
  - `ca_pem` overrides the system trust store, and `cert_pem` and `key_pem` supply a client certificate.
  - TLS options accept inline PEM strings only, `wss` never downgrades to plaintext, and builds without TLS return `nil, "tls_unavailable"`.
- `compression = true` offers `permessage-deflate` and falls back to uncompressed when unavailable or rejected.
- `compression_min_bytes` affects outbound messages only. Incoming decompressed messages still obey `max_message`.
- `heartbeat_interval_ms` sends pings and closes with `heartbeat_timeout` when no pong arrives within `heartbeat_timeout_ms`.
- `reconnect` starts after the first successful connection, and initial connect failures do not retry.
- Reconnect retries `connect_error`, `connection_closed`, `timeout`, `io_error`, and `heartbeat_timeout`.
- Exhausted attempts deliver `reconnect_exhausted` through `on_error` before `on_close`.

```lua
local socket = selenite.ws.connect("ws://127.0.0.1:8090/echo", {
    on_open = function(self)
        self:send("hello")
    end,
    on_message = function(self, message, binary)
        if not binary then
            print(message)
        end
    end,
    on_error = function(self, err)
        print(err.code, err.message)
    end,
})
```

## Server

```text
selenite.ws.listen([host,] port [, options]) -> server
```

`host` defaults to `127.0.0.1`.\
Pass `host = "0.0.0.0"` to bind a wildcard address or a specific interface address to bind that interface.\
A `port` of `0` selects an ephemeral port reported by `server:port()`.\
The table form is also accepted:

```lua
local server = selenite.ws.listen({ host = "127.0.0.1", port = 8090 })
```

`listen` binds before it returns, and there is no separate start call.

### Server options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `on_open` | function | nil | Called with `(self)` per accepted connection |
| `on_message` | function | nil | Called with `(self, data, binary)` |
| `on_close` | function | nil | Called with `(self)` |
| `on_error` | function | nil | Reserved for server-level errors |
| `subprotocols` | table | empty | Supported subprotocols, selected from the client offer |
| `max_body_bytes` | integer | 8388608 | Cap on initial HTTP payload and message size, `0` uses the 64 MiB default |
| `send_queue_capacity` | integer | 256 | Outbound frame queue capacity per connection |
| `compression` | boolean | false | Negotiate `permessage-deflate` when zlib is built |
| `compression_min_bytes` | integer | 256 | Minimum outbound message size for compression, `0` compresses all, negative uses the default |
| `tls` | boolean | false | Listener TLS switch, true or `cert_pem`/`key_pem` accepts `wss` |
| `cert_pem` | string | nil | Inline PEM certificate chain, enables TLS |
| `key_pem` | string | nil | Inline PEM private key, enables TLS |
| `io_workers` | string or integer | `"1"` | I/O worker count, `0` for inline I/O, `"auto"`, or an integer capped by runtime `io_threads` |

- `io_workers = 0` runs the server inline on the owner thread and switches an idle online runtime to inline `io_threads = 0`.
- `io_workers = "auto"` resolves from the runtime CPU budget and is capped by the runtime `io_threads`.
  - A one-core CPU budget selects inline mode.
- An integer above the runtime `io_threads` returns `nil, "io_workers_unavailable"`.
- Explicit positive `io_workers` on an inline runtime returns `nil, "io_workers_unavailable"`.
- Omitting `io_workers` selects `0` on an inline runtime and `1` otherwise.
- Invalid values return `nil, "invalid_argument"`.
- `compression = true` selects `permessage-deflate` from client offers with no context takeover on both sides, and clients that do not offer it stay uncompressed.
- Calls on the same fixed host and port in the same runtime return the existing server userdata instead of attempting a second bind.
  - `port = 0` creates a distinct server on each call.
  - Closing the server or collecting its userdata releases the endpoint for reuse.

#### Server listener TLS

- Client TLS follows the scheme: `ws` is plaintext, `wss` enables TLS.
- A listener has no scheme, so it opts in with `tls = true`, `cert_pem`, or `key_pem`.
- TLS requires TLS support, and without it `listen` returns `nil, "tls_unavailable"`.
- With nonempty `subprotocols`, the server selects the first supported value the client offered, and empty `subprotocols` negotiates none.

### Server methods

```text
server:connections() -> table
server:close() -> boolean
server:stop() -> boolean
server:port() -> integer
server:host() -> string
server:id() -> integer
server:is_running() -> boolean
server:io_workers() -> integer
```

- `connections()` returns a new array of active server sockets in accept order.\
  Each entry has the same methods as a server socket, including `id()`, and closed sockets are omitted.
- `close` and `stop` are aliases that stop the server, close active server sockets and upgraded HTTP WebSocket sockets, cancel pending handshakes, and release callbacks.

### Example

```lua
local done = false

local server = selenite.ws.listen("127.0.0.1", 8090, {
    on_message = function(self, message, binary)
        self:send(message, { binary = binary })
    end,
    on_error = function(self, err)
        print("server error:", err.code, err.message)
    end,
})

local client = selenite.ws.connect("ws://127.0.0.1:" .. tostring(server:port()) .. "/echo", {
    on_open = function(self)
        self:send("hello")
    end,
    on_message = function(self, message)
        print("echo:", message)
        done = true
    end,
})

while not done do
    selenite.runtime()
    selenite.util.sleep(0.01)
end

client:close()
server:close()
```

## Socket

```text
socket:on_open(fn) -> socket
socket:on_message(fn) -> socket
socket:on_disconnect(fn) -> socket
socket:on_reconnect(fn) -> socket
socket:on_close(fn) -> socket
socket:on_error(fn) -> socket
socket:send(data [, options]) -> boolean, err
socket:send_binary(data) -> boolean, err
socket:close() -> boolean
socket:is_open() -> boolean
socket:is_closed() -> boolean
socket:protocol() -> string
socket:compression() -> string
socket:id() -> integer
```

- Handler methods register or replace one callback and return the socket.
- Passing `nil` or `false` to a handler method clears that callback.
- `on_disconnect` and `on_reconnect` are client callbacks used with `reconnect`.
- `send` sends text by default, `{ binary = true }` selects binary, and `send_binary` sends binary directly.
- With negotiated compression, outbound messages at or above the threshold are deflated when the result is smaller and otherwise sent uncompressed.
- `send` returns `nil, "queue_full"` at outbound queue capacity and `nil, "closed"` on a closed socket.
- `on_message` receives `(self, data, binary)` with `binary` true for binary frames, and binary-safe Lua strings work on client and server sockets.
- `is_open()` and `is_closed()` report transport state, and `protocol()` returns the negotiated subprotocol or an empty string.
- `compression()` returns `"permessage-deflate"` when negotiated or an empty string otherwise.
- `id()` returns the runtime-unique socket identifier used by `server:connections()` entries.
- `on_error` receives protocol errors with `code = "protocol_error"` before the close frame and heartbeat failures with `code = "heartbeat_timeout"`.
- Closed sockets receive no further callbacks.
- A user `close` marks the handle closed without `on_close`, while a peer or server close fires `on_disconnect` when reconnect is scheduled and `on_close` once when it is not.
- Peer close frames echo the same close code while open, and invalid close payloads close with `1002` or `1007`.
- The frame codec handles fragmented messages, continuation frames, ping and pong, and 7, 16, and 64 bit payload lengths.
- A compressed message sets RSV1 on its first data frame only, invalid compressed payloads close with `1002`, and decompressed messages larger than the message cap close with `1009`.

## HTTP upgrade routes

A `selenite.http` server can host WebSocket connections on a path over HTTP/1.1 upgrades and TLS HTTP/2 extended CONNECT:

```lua
local server = selenite.http.serve("127.0.0.1", 8080)

server:ws("/socket", {
    on_message = function(socket, data, binary)
        socket:send(data, { binary = binary })
    end,
})
```

The upgrade route returns a socket with the same methods as a client socket.\
`server:connections()` on the HTTP server returns the active WebSocket sockets created by `server:ws` routes.\
The handler table also accepts `subprotocols`, `compression`, and `compression_min_bytes` with the same defaults as `selenite.ws.listen`.\
Registering the same path again replaces the existing upgrade route, and passing `nil` or `false` as the handler table with `server:ws(path, nil | false)` removes it.\
A normal HTTP handler cannot upgrade in place, register the path with `server:ws` instead.

Over TLS, the HTTP/2 server advertises `SETTINGS_ENABLE_CONNECT_PROTOCOL` and accepts RFC 8441 extended CONNECT on `server:ws` routes.

- Extended CONNECT requires `:method = CONNECT`, `:protocol = websocket`, `:scheme = https`, TLS, and no request body.
- The upgrade response uses status `200` without `Sec-WebSocket-Accept`, and WebSocket frames travel as HTTP/2 DATA frames on the same stream.
- `Sec-WebSocket-Protocol`, `compression`, and `compression_min_bytes` work the same as HTTP/1.1 upgrades.
- h2c extended CONNECT is unsupported, and legacy HTTP/2 Upgrade requests return `400`.

### Handshake authorization

Add `on_handshake` to check the upgrade request before the socket opens.\
It receives a `ctx` with `request` in the same shape as an HTTP handler `req` and `accept`/`reject`:

```lua
local server = selenite.http.serve("127.0.0.1", 8080)
server:ws("/socket", {
    on_handshake = function(ctx)
        if ctx.request.query.token ~= "ok" then
            return ctx:reject(403, "forbidden")
        end
        ctx:accept()
    end,
})
```

- `ctx:accept()` lets the upgrade proceed.
- `ctx:reject([status][, body])` writes status (default `401`) and closes so the client never upgrades.
  - The callback may settle later, call `accept` or `reject` from an async callback while the connection waits.
- `handshake_timeout_ms` (default `5000`, per route) rejects a pending handshake with `408`.
- `on_handshake` runs as a runtime callback, so `selenite.util.await` returns `nil, "reentrant"` and the callback form is required.
- `ctx.request.headers` keeps client casing while names are case-insensitive, normalize if a spelling matters.
- HTTP/1.1 upgrades validate method, `Upgrade`, `Connection`, `Sec-WebSocket-Version: 13`, and `Sec-WebSocket-Key`, and invalid upgrades return `400` or `426` before the socket opens.
- HTTP/2 extended CONNECT validates `CONNECT`, `websocket` protocol, `https` scheme, TLS, and an empty body, and invalid requests return `400` before the socket opens.

## Security defaults

- The standalone server binds to `127.0.0.1` unless an explicit host is supplied.
- Handshake payloads cap at `max_body_bytes` (8 MiB default) at the transport layer.
- `wss` verifies peer certificate and host name by default.
- Message size caps at `max_message` on clients and `max_body_bytes` on servers, and oversized messages close with `1009`.
- Malformed frames, masked server frames, unmasked client frames, and reserved bits close with `1002`.
  - RSV1 requires negotiated `permessage-deflate` on the first frame of a data message.
- Compressed messages are bounded by the same message cap after decompression.

## Threading

- Sockets are owned by the runtime with no per-session or per-socket writer threads.
- Callbacks run only on the owner thread inside `selenite.runtime()`, never before the next call.
- `send` is non-blocking and preserves ordering across concurrent sends.
- Closing stops reads and writes, drops queued callbacks, and delivers `on_close` once.

## Limits

- One message callback per socket.
- Client `max_message` rejects larger messages when positive, and `0` uses the 64 MiB cap.
- Server message size uses `max_body_bytes`, and `0` uses the 64 MiB cap.
- On `server:ws`, the message cap follows the current HTTP server `max_body_bytes`.
- `send_queue_capacity` bounds outbound frames per socket.
- `compression_min_bytes` affects outbound compression only, and `0` compresses all nonempty eligible messages.
- Upgrades use `server:ws`, and normal HTTP handlers cannot upgrade in place.

## Errors

Errors use the shared error table with `code` and `message`.

| Code | Meaning |
| --- | --- |
| `tls_unavailable` | `wss` or TLS listener used without TLS support |
| `io_workers_unavailable` | Server `io_workers` exceeds the runtime `io_threads` or inline mode cannot be enabled |
| `queue_full` | Outbound frame queue at capacity |
| `closed` | Socket is closed |
| `protocol_error` | Protocol error delivered through `on_error` before the close frame |
| `heartbeat_timeout` | Heartbeat ping received no pong before `heartbeat_timeout_ms` |
| `reconnect_exhausted` | Reconnect attempts reached `max_reconnect_attempts` |
| `reentrant` | `selenite.util.await` called inside `on_handshake` |

## See also

- [HTTP](HTTP) for HTTP servers with WebSocket upgrade routes.
- [Runtime](Runtime) for the queue and callback model.
- [Raw](Raw) for the lower-level TCP transport.
