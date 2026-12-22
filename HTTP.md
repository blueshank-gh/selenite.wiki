# HTTP

`selenite.http` provides an asynchronous HTTP client and server.\
TLS is selected from the URL scheme: `http` is plaintext, `https` requires a build with TLS.\
HTTP/2 over TLS is available when built with nghttp2.

## Client

```text
selenite.http(url [, callback] [, options]) -> request
selenite.http.get(url [, callback] [, options]) -> request
selenite.http.post(url [, callback] [, options]) -> request
selenite.http.put(url [, callback] [, options]) -> request
selenite.http.patch(url [, callback] [, options]) -> request
selenite.http.delete(url [, callback] [, options]) -> request
selenite.http.head(url [, callback] [, options]) -> request
selenite.http.options(url [, callback] [, options]) -> request
```

`method` defaults to `GET`, and the wrappers preset it and accept the same arguments.\
A table second argument is treated as `options` with no callback.

### Options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `method` | string | `GET` | HTTP method, ignored by wrappers |
| `headers` | table | empty | String header pairs, names and values validated |
| `parameters` | table | empty | URL-encoded query parameters merged into the URL |
| `cookies` | table | empty | Cookie pairs merged into `Cookie` unless `headers.cookie` is set |
| `body` | string | empty | Request body |
| `timeout_ms` | integer | 30000 | Connect timeout and idle timeout from last header or body activity |
| `follow_redirects` | boolean | false | Follow 3xx responses |
| `redirect_policy` | string | `safe` | `safe` refuses unsafe cross-host redirects, `all` allows them, HTTPS to HTTP always refused |
| `max_redirects` | integer | 10 | Redirect hop limit, capped at 100 |
| `verify_tls` | boolean | true | Verify the peer certificate for `https` |
| `http_version` | string | `auto` | `auto`, `1.0`, `1.1`, `2` over TLS, `2-prior-knowledge` for cleartext h2c, or `3` |
| `proxy` | string | empty | Proxy URL, empty disables proxy including environment proxies |
| `ca_pem` | string | nil | Inline PEM CA bundle for `https` |
| `max_response_bytes` | integer | 8388608 | Larger bodies fail with `response_too_large`, `0` disables the explicit cap |
| `on_error` | function | nil | Called with the error table on failure |

### Client notes

- TLS never downgrades, even with `redirect_policy = "all"`, and `https` without TLS returns `nil, "tls_unavailable"` before socket work.
- Invalid headers, control characters, malformed URLs, authority userinfo, and invalid ports return `nil, "invalid_argument"`, and URLs require numeric ports in `1..65535`.

### Callback

The callback receives the response table, or `(nil, error)` on failure when `on_error` is unset.\
Callbacks run only inside `selenite.runtime()` on the owner thread.

### Example

```lua
local request = selenite.http.get("http://127.0.0.1:8080/health", function(response, err)
    if err then
        print(err.code, err.message)
        return
    end
    print(response.status, response.body)
end, {
    headers = { accept = "text/plain" },
    parameters = { probe = "1" },
    timeout_ms = 5000,
})
```

A POST uses the wrapper with headers and a body:

```lua
local request = selenite.http.post("http://127.0.0.1:8080/submit", function(response, err)
    if err then
        print(err.code, err.message)
        return
    end
    print(response.status, response.body)
end, {
    headers = { ["content-type"] = "application/json" },
    body = selenite.codecs.json.encode({ ok = true }),
})
```

### Query parameters

`parameters` merges into an existing query, appending new keys and replacing existing keys. On `https://example.com/?a=true`, setting `a = "ok"` and adding `b = "true"` produces `?a=ok&b=true`.

```lua
local request = selenite.http.get("https://example.com/?a=true", nil, {
    parameters = { a = "ok", b = "true" },
})
```

### Request handle

```text
request:on_response(fn) -> request
request:on_error(fn) -> request
request:await() -> response, err
request:close() -> boolean
request:cancel() -> boolean
request:id() -> integer
```

- `on_response` and `on_error` register or replace a callback and return the request.
- Passing `nil` or `false` to `on_response` or `on_error` clears that callback.
- `await()` yields the current coroutine until completion and returns the response or `nil, err`.
- `close()` and `cancel()` cancel an in-flight transfer, release callbacks, and return `true`, or `false` if already closed.
- Settled requests close automatically, so `close()` after `await()` or the callback returns `false`.
  - Keep a reference only while in flight, or call `close()` to cancel early.

```lua
local response, err = selenite.util.await(function()
    local request = selenite.http.get("http://127.0.0.1:8080/health")
    return request:await()
end, 5.0)
```

### Response table

| Field | Type | Meaning |
| --- | --- | --- |
| `status` | integer | HTTP status code |
| `reason` | string | Reason phrase |
| `headers` | table | Response headers with lowercase names |
| `body` | string | Response body |
| `url` | string | Requested URL |
| `http_version` | string | Negotiated protocol version, for example `1.1` or `2` |

- With `follow_redirects`, `status` and `body` describe the final response while `url` reports the original.
- Bodies above `max_response_bytes` fail with `response_too_large`.
- HTTP/2 and HTTP/3 depend on libcurl.
  - `2` negotiates HTTP/2 over TLS and uses HTTP/1.1 on plaintext URLs.
  - `2-prior-knowledge` sends cleartext HTTP/2 without ALPN or a `Upgrade` request. Use it only with h2c prior-knowledge servers. Selenite's HTTP server does not support h2c.

## Streaming

```text
selenite.http.stream(url [, callback] [, options]) -> request
```

`stream` shares the client transport options and method wrappers: `headers`, `cookies`, `body`, `timeout_ms`, `follow_redirects`, `redirect_policy`, `max_redirects`, `verify_tls`, `http_version`, `proxy`, `ca_pem`, and `max_response_bytes`.\
The callback receives one response table per decoded chunk:

| Field | Type | Meaning |
| --- | --- | --- |
| `status` | integer | `100` while streaming, terminal status on the final call, or `0` on transport failure |
| `reason` | string | Reason phrase on the final call |
| `headers` | table | Response headers with lowercase names |
| `body` | string | Decoded chunk, empty on the final call |
| `done` | boolean | `false` while streaming, `true` on the final call |
| `url` | string | Requested URL |
| `http_version` | string | Negotiated protocol version on the final call |

- Returning `false` cancels the transfer, closes the handle, and releases the callback.
- Transport failure or timeout arrives as a final chunk with `status = 0`.
  - There is no `on_error` option.
- Streams expose `close()`, `cancel()`, and `id()` without `await`, and release the handle when `done = true` arrives.

```lua
local request = selenite.http.stream("http://127.0.0.1:8080/events", function(chunk)
    if chunk.done then
        print("finished", chunk.status)
    else
        io.write(chunk.body)
    end
end)
```

## Server

```text
selenite.http.serve([host,] port [, options]) -> server
```

`host` defaults to `127.0.0.1`. Pass `0.0.0.0` for a wildcard or an interface address.\
A `port` of `0` selects an ephemeral port reported by `server:port()`.\
`serve` binds before it returns.

```lua
local server = selenite.http.serve({ host = "127.0.0.1", port = 8080 })
```

### Server options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `on_request` | function | nil | Fallback when no route matches |
| `on_error` | function | nil | Reserved for server-level errors |
| `max_body_bytes` | integer | 8388608 | Request body cap and `server:ws` message cap, `0` disables the request body cap and uses the 64 MiB WebSocket fallback |
| `max_response_bytes` | integer | initial `max_body_bytes` | Buffered response cap before `response_too_large`, `0` disables, streaming responses unaffected |
| `max_header_bytes` | integer | 65536 | Aggregate request line and header byte limit before `431`, `0` disables |
| `max_headers` | integer | 100 | Request header count limit before `431`, `0` disables |
| `max_header_name_bytes` | integer | 256 | Single header name byte limit before `431`, `0` disables |
| `max_header_value_bytes` | integer | 8192 | Single header value byte limit before `431`, `0` disables |
| `max_url_bytes` | integer | 8192 | Request target byte limit before `414`, `0` disables |
| `header_timeout_ms` | integer | 30000 | Header receive deadline |
| `body_timeout_ms` | integer | 30000 | Body receive deadline |
| `idle_timeout_ms` | integer | 60000 | Cap on header, body, and keep-alive waits |
| `keep_alive_timeout_ms` | integer | 60000 | Idle wait for the next request on a kept-alive connection |
| `handler_timeout_ms` | integer | 30000 | Handler deadline, `504` before response start and close otherwise |
| `write_timeout_ms` | integer | 30000 | Single response write deadline |
| `max_connections` | integer | 1024 | Concurrent accepted connection cap, `0` disables |
| `backlog` | integer | 1024 | Listener backlog |
| `http2` | boolean | true when compiled in | HTTP/2 over TLS with ALPN `h2`, `nil, "http2_unavailable"` when `true` without support |
| `max_concurrent_streams` | integer | 100 | HTTP/2 streams per connection, `0` disables the explicit cap |
| `max_header_list_size` | integer | 65536 | HTTP/2 decoded header bytes with 32 byte per header overhead before `431`, `0` disables |
| `stream_buffer_bytes` | integer | 1048576 | HTTP/2 per-stream response buffer high-water mark |
| `shutdown_timeout_ms` | integer | 1000 | HTTP/2 GOAWAY drain before active streams and connections close |
| `http3` | boolean | false | HTTP/3 over UDP when compiled in, `nil, "http3_unavailable"` when unavailable |
| `alt_svc` | boolean | true | `Alt-Svc` on HTTP/1.1 and HTTP/2 responses while HTTP/3 is active |
| `expose_errors` | boolean | false | Return handler error text instead of generic message |
| `send_queue_capacity` | integer | 256 | WebSocket upgrade outbound frame queue capacity, valid values 1 to 65536, invalid values use the default |
| `compression` | boolean | false | Response compression when zlib is built, request decoding follows build flag |
| `compression_min_bytes` | integer | 256 | Buffered body minimum for compression, `0` compresses all, negative uses default |
| `tls` | boolean | false | Listener TLS switch, true or `cert_pem`/`key_pem` accepts `https` |
| `cert_pem` | string | nil | Inline PEM certificate chain, enables TLS |
| `key_pem` | string | nil | Inline PEM private key, enables TLS |
| `io_workers` | string or integer | `"1"` | I/O worker count, `0` for inline I/O, `"auto"`, or an integer capped by runtime `io_threads` |

- Startup-only options are `host`, `port`, `on_request`, `on_error`, `tls`, `cert_pem`, `key_pem`, `backlog`, `http2`, `http3`, `alt_svc`, and `io_workers`.
- Other server options are tunable at runtime through `server:configure`, and `server:config` reports their current values.
- Size limits accept `0` to disable the cap, and negative numeric values reset that option to its default.
- Timeouts use `0` to disable the timer, and negative values reset to the default timeout.
- `max_response_bytes` defaults to the initial `max_body_bytes` value and is independent of it after creation.
- `max_response_bytes` caps buffered `res:send` and `res:json` responses only, and streaming responses are not capped.
- `io_workers = 0` runs the server inline on the owner thread and switches an idle online runtime to inline `io_threads = 0`.
- `io_workers = "auto"` resolves from the runtime CPU budget and is capped by the runtime `io_threads`.
  - A one-core CPU budget selects inline mode.
- An integer above the runtime `io_threads` returns `nil, "io_workers_unavailable"`.
- Explicit positive `io_workers` on an inline runtime returns `nil, "io_workers_unavailable"`.
- Omitting `io_workers` selects `0` on an inline runtime and `1` otherwise.
- Invalid values return `nil, "invalid_argument"`.
- Calls on the same explicit host and port in the same runtime return the existing server userdata instead of attempting a second bind.
  - If the repeated call supplies an options table, its tunable options are validated and applied.
  - Startup-only keys in a repeated call are ignored, and routes, middleware, WebSocket routes, `on_request`, and `on_error` are not replaced.
  - Invalid tunable options in a repeated call return `nil, "invalid_argument"` and leave the existing server unchanged.
  - `port = 0` creates a distinct server on each call.
  - Closing the server or collecting its userdata releases the endpoint for reuse.
- Registering the same method and path again replaces the existing route handler.
- Passing `nil` or `false` as the final route handler removes the exact `method` and `path` route.
  - Route removal does not accept middleware arguments.
  - Removing a route affects later requests, while in-flight requests keep their copied callbacks.

### Routes

```text
server:route(method, path [, middleware ...], handler) -> server
server:connections() -> table
server:get(path [, middleware ...], handler) -> server
server:post(path [, middleware ...], handler) -> server
server:put(path [, middleware ...], handler) -> server
server:delete(path [, middleware ...], handler) -> server
server:patch(path [, middleware ...], handler) -> server
server:head(path [, middleware ...], handler) -> server
server:options(path [, middleware ...], handler) -> server
server:ws(path, handlers) -> server
server:configure(options) -> server | nil, code, message
server:config() -> table
server:close() -> boolean
server:stop() -> boolean
server:port() -> integer
server:host() -> string
server:id() -> integer
server:is_running() -> boolean
server:io_workers() -> integer
```

- `route("*", path, ...)` matches every method.
- Routes match the decoded path without query.
  - `:name` captures one segment into `req.params.name`, and trailing `*` captures the rest into `req.params.rest`.
  - `{...}` marks an optional group that may be omitted as a unit, groups may nest, and `{/}` makes one trailing slash optional.
  - `:name?` and trailing `/?` are shorthand for `{/:name}` and `{/}`.
  - Absent optional parameters are omitted from `req.params`.
  - Unbalanced braces fall back to literal path text.
- Routes are selected by specificity regardless of registration order, static segments beat `:name` segments, which beat trailing `*`, and optional group segments rank below their required equivalents, with registration order breaking ties.
- `CONNECT` and `TRACE` return `405`.
  - Route-level middleware runs before the handler.
  - `close` and `stop` are aliases.
- `connections()` returns a new array of active WebSocket sockets created by `server:ws` routes, and ordinary HTTP connections are not exposed as Lua handles.

```lua
local server = selenite.http.serve("127.0.0.1", 8080)
server:get("/profile/:name{/:tab}{/}", function(req, res)
    local tab = req.params.tab or ""
    res:send(req.params.name .. ":" .. tab)
end)
```

### Live configuration

- `server:configure(options)` validates and applies tunable options to the running server and returns the server.
  - A partial table changes only the options it mentions.
  - `max_connections` applies to new connections, while existing connections stay usable.
  - `server:ws` uses the current `max_body_bytes` for new upgrades, with `0` using the 64 MiB fallback.
- `server:config()` returns a fresh table of current tunable values, and mutating it does not affect the server.
- `server:configure` returns `nil, "immutable_option"` for startup-only options, `nil, "invalid_argument"` for a non-table, unknown key, or wrong value type, and `nil, "closed"` after close begins.
- Failed configure calls leave the server unchanged.

```lua
local server = selenite.http.serve("127.0.0.1", 8080, {
    max_body_bytes = 1024 * 1024,
})

server:configure({
    max_body_bytes = 256 * 1024,
    max_response_bytes = 0,
    max_header_value_bytes = 4096,
    handler_timeout_ms = 15000,
})

local current = server:config()
```

```lua
local server = selenite.http.serve("127.0.0.1", 8080, {
    on_request = function(req, res)
        res:status(404)
        res:send("not found")
    end,
})
server:get("/users/:id", function(req, res)
    res:send("user " .. req.params.id)
end)
```

### Middleware and route groups

- `server:use([prefix,] fn)` adds middleware, and `prefix` matches decoded path prefixes (`/` matches every request, `/api` matches `/api` and `/api/x` but not `/apix`).
- `server:group(prefix, fn)` passes a chainable group object with `use`, `route`, method helpers, and `group`, and returns the server.
- Middleware runs in registration order before route matching and the `on_request` fallback, with a shared per-request `req.state` table.
- Middleware is `fn(req, res, next)` and error middleware is `fn(err, req, res, next)`, terminal handlers may omit `next`.
- Middleware may `:await()` before `next()`, `next()` returns immediately, downstream runs after the middleware returns, and repeated `next()` returns false.
- Sending or finishing short-circuits the chain, while a stage that neither continues nor responds gets a generic `500`.
- `next(err)` or a thrown error enters error middleware, unhandled errors use the generic `500` and `expose_errors` behavior, errors after headers start close or reset the stream, and WebSocket upgrade routes skip middleware.

```lua
local server = selenite.http.serve("127.0.0.1", 8080)
server:use(function(req, res, next)
    req.state.started = selenite.util.now()
    next()
end)
server:use("/admin", function(req, res, next)
    if req.headers.authorization == nil then
        res:status(403)
        res:send("forbidden")
        return
    end
    next()
end)
server:group("/api", function(group)
    group:get("/items/:id", function(req, res)
        res:json({ id = req.params.id })
    end)
end)
server:use(function(err, req, res, next)
    res:status(500)
    res:send("internal error")
end)
```

### Routers

```text
selenite.http.router() -> router

router:use([prefix,] fn) -> router
router:route(method, path [, middleware ...], handler) -> router
router:get(path [, middleware ...], handler) -> router
router:post(path [, middleware ...], handler) -> router
router:put(path [, middleware ...], handler) -> router
router:delete(path [, middleware ...], handler) -> router
router:patch(path [, middleware ...], handler) -> router
router:head(path [, middleware ...], handler) -> router
router:options(path [, middleware ...], handler) -> router
```

- Pass a router as the final argument to a server route helper to mount it under that path.
  - `server:get("/foo", router)` mounts the router for `GET` routes under `/foo`.
  - `server:route("*", "/foo", router)` mounts all router methods under `/foo`.
  - Router routes whose method does not match the mount method are skipped, and `*` routes become the mount method.
- Mounted paths keep the full request path in `req.path`, and `req.params` includes parameters from both mount and router paths.
- Router middleware runs only for requests matched by routes inside that router.
  - `router:use([prefix,] fn)` matches prefixes relative to the router root.
  - Mount route-level middleware runs before router middleware, which runs before route-level middleware and the handler.
  - Router error middleware applies only to mounted routes from that router.
- Passing `nil` or `false` to a router route helper removes that route from the router for future mounts.
- Mounting copies the router routes and middleware.
  - Adding or removing routes or middleware on the router later does not change existing mounts.
  - The same router can be mounted on multiple servers and prefixes.
- Routers mount only on servers.
  - Mounting a router inside another router is not supported.

```lua
local foo = selenite.http.router()
foo:use(function(req, res, next)
    req.state.foo = true
    next()
end)
foo:get("/bar", function(req, res)
    res:send(req.path)
end)

local server = selenite.http.serve("127.0.0.1", 8080)
server:get("/foo", foo)
server:get("/bar", function(req, res)
    res:send(req.path)
end)
```

### Sessions

```text
selenite.http.sessions([options]) -> middleware | nil, err
```

- Returns a middleware for `server:use(sessions)`.
  - It loads the cookie session into `req.session` and persists changes after the terminal handler or error middleware.
- Missing libsodium returns `nil, "sodium_unavailable"`.
  - Invalid options return `nil, "invalid_argument"` without echoing secret values.
- Session IDs come from the sodium CSPRNG and are sealed in a hex cookie.
  - Invalid, tampered, or expired cookies become a fresh session.
- `req.secure` is true for TLS HTTP/1.1 and HTTP/2 and false for plaintext.

#### Options

Cookie fields may be nested under `cookie` or given as top-level aliases. Nested fields win.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `secret` | string | generated | Secret, random per instance when omitted |
| `cookie` | table | empty | Cookie table |
| `name` | string | `sid` | Cookie name, also `cookie.name` |
| `path` | string | `/` | Cookie path, also `cookie.path` |
| `domain` | string or nil | nil | Optional domain, also `cookie.domain` |
| `http_only` | boolean | true | Emit `HttpOnly`, also `cookie.http_only` |
| `secure` | boolean or string | `auto` | `auto` emits `Secure` on TLS, `true` forces it, `false` disables it, also `cookie.secure` |
| `same_site` | string | `lax` | `strict`, `lax`, or `none`, case-insensitive, also `cookie.same_site` |
| `max_age` | integer | derived | `Max-Age` seconds, `0` omits it, also `cookie.max_age` |
| `idle_timeout_ms` | number | 86400000 | Idle milliseconds, `0` disables expiry |
| `idle_timeout` | number | 86400 | Idle seconds alias when `idle_timeout_ms` is absent |
| `absolute_timeout_ms` | number | 604800000 | Absolute milliseconds, `0` disables expiry |
| `absolute_timeout` | number | 604800 | Absolute seconds alias when `absolute_timeout_ms` is absent |
| `store` | table | memory store | Custom store |
| `max_entries` | integer | 1024 | Memory entry cap, positive |
| `capacity` | integer | nil | Alias for `max_entries` when absent |

- A generated secret is random per instance.
  - Provide a stable `secret` for restarts or a shared store.
- Idle timeout slides on valid requests.
  - Absolute expiry does not.
  - Expired sessions are destroyed and become fresh.
- When both absolute fields are unset and `max_age` is positive, absolute expiry defaults to `max_age` seconds.
- Rotation or destruction replaces the pending `Set-Cookie` so a request sends one session cookie.

#### Methods

```text
req.session:rotate([new_data]) -> true | nil, err
req.session:regenerate([new_data]) -> true | nil, err
req.session:destroy() -> true
req.session:clear() -> true
req.session:save() -> true | nil, err
```

- `req.session` is a JSON-serializable table available in middleware, handlers, and `on_request`.
  - Reserved methods are not serialized.
- `rotate` and `regenerate` create a new ID, destroy the old entry, update the cookie, and persist immediately.
  - No argument preserves data.
  - Invalid data returns `nil, err`.
- `destroy` and `clear` clear data, destroy the entry, and emit a clearing `Set-Cookie` with `Max-Age=0` while keeping path, domain, secure, HTTP-only, and SameSite flags.
- `save` validates and persists immediately, refreshes `last_seen_at`, and refreshes the cookie.
- Failures return `{ code, message }` with one of `invalid_argument`, `invalid_session_data`, `invalid_state`, `sodium_unavailable`, `finished`, or `store_error`.
- Invalid data is never persisted.
  - Automatic persistence reports source `http session`.
- Call `rotate` and `destroy` before sending.
  - Buffered responses wait for persistence.
  - Started streams cannot receive cookie changes.

#### Store interface

The default store is bounded in memory for development and single-process use. Use a custom store for multi-process or durable storage.

A custom store has `get` or `load`, `set` or `save`, and `destroy` functions:

```text
get(id) -> record | nil [, err]
set(id, record) -> value [, err]
destroy(id) -> value [, err]
load(id) -> record | nil [, err]
save(id, record) -> value [, err]
```

- Methods may return synchronously or return a promise or awaitable with `await()`.
  - The middleware awaits results in its task coroutine.
- Failures report source `http session`.
  - A failed `get` starts a fresh session, a failed `set` leaves the session unsaved, and a failed `destroy` reports after the request continues.
- Concurrent requests use last-write-wins.

| Field | Type | Meaning |
| --- | --- | --- |
| `data` | table | Plain JSON-serializable data |
| `created_at` | number | Creation time, Unix epoch milliseconds, preserved across rotation |
| `last_seen_at` | number | Last activity, Unix epoch milliseconds |
| `expires_at` | number or nil | Absolute expiry, Unix epoch milliseconds |
| `idle_expires_at` | number or nil | Idle expiry, Unix epoch milliseconds |

```lua
local records = {}
local sessions = assert(selenite.http.sessions({
    secret = "shared-secret",
    store = {
        get = function(id)
            return selenite.util.promise(function()
                return records[id]
            end)
        end,
        set = function(id, record)
            return selenite.util.promise(function()
                records[id] = record
                return true
            end)
        end,
        destroy = function(id)
            records[id] = nil
            return true
        end,
    },
}))
```

```lua
local sessions = assert(selenite.http.sessions({
    secret = "replace-with-a-long-random-secret",
    cookie = { name = "sid", same_site = "lax", http_only = true },
    idle_timeout_ms = 1800000,
}))
local server = selenite.http.serve("127.0.0.1", 8080)
server:use(sessions)
server:post("/login", function(req, res)
    req.session.user = req.body
    res:send("ok")
end)
server:post("/logout", function(req, res)
    req.session:destroy()
    res:send("bye")
end)
```

### Handler

- A handler is `function(req, res)` or `function(req, res, next)` and runs as a coroutine task on the owner thread during `selenite.runtime()`.
- A handler can await directly, such as `request:await()` or `promise:await()`, and awaiting yields only that task while other work continues.
- Do not call `selenite.util.await` inside a handler, it returns `nil, "reentrant"`.

`req` fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `method` | string | Request method |
| `path` | string | Decoded path without query string |
| `query` | table | Parsed query string |
| `params` | table | Structured path parameters |
| `headers` | table | Request headers |
| `cookies` | table | Parsed `Cookie` header |
| `secure` | boolean | True for TLS HTTP/1.1 or HTTP/2, false for plaintext |
| `body` | string | Body after transport and supported content decoding |
| `content_encoding` | string or nil | Lowercased single request `Content-Encoding` such as `"gzip"`, `"deflate"`, or `"identity"`, nil when absent |
| `peer` | table | `{ host = ..., port = ... }` |
| `http_version` | string | Protocol version string |
| `state` | table | Shared per-request middleware and handler table, empty by default |

### Request body parsers

```text
req:json([options]) -> value, err
req:form([options]) -> table, err
```

- `req:json` decodes `req.body` with `selenite.codecs.json.decode` and returns the decoded Lua value, JSON `null` returns `nil` without error, and an empty body returns `nil, "invalid_json"`.
- `req:form` decodes `application/x-www-form-urlencoded` into a string table whenever called, without requiring or validating `Content-Type`, and multipart data is not parsed.
- Both helpers leave raw `req.body` unchanged and work in server middleware, route-level middleware, route handlers, error middleware, and fallback `on_request`.

`req:json` options (`req:form` accepts only `limit` with the same rules):

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `limit` | integer | server `max_body_bytes`, or `8388608` when cap is `0` | Max body bytes, cannot exceed a set server cap, `0` allows only an empty body |
| `strict_content_type` | boolean | true | Require `application/json` case-insensitive with optional parameters, `false` skips |
| `depth_limit` | integer | 128 | JSON nesting limit forwarded to `selenite.codecs.json.decode` |
| `max_depth` | integer | 128 | Alias for `depth_limit` |
| `max_input_bytes` | integer | 8388608 | Codec input cap, effective cap is the smaller of `limit` and `max_input_bytes` |

#### Parsing notes

- Bodies above the effective limit return `too_large`.
  - `invalid_argument` covers non-table options, invalid `limit`, `strict_content_type`, or forwarded decoder options.
- `req:form` treats `+` as space, percent-decodes keys and values, returns `invalid_form` on malformed escapes, and uses last-value-wins on duplicates.
  - Empty values and keys without `=` become empty strings, empty `&` segments are skipped, and an empty body returns an empty table.

### Response methods

```text
res:status(code) -> res
res:header(name, value) -> res
res:headers(table) -> res
res:json(value) -> res
res:redirect(url [, status]) -> res
res:cookie(name, value [, options]) -> res
res:send(body) -> res
res:write(chunk) -> boolean, err
res:finish([chunk]) -> boolean, err
res:drain() -> boolean, err
```

- `status` accepts 100 to 599, `header` validates the name and value and sets one header, and `headers` sets or replaces several from a string table.
- `json` encodes with `selenite.codecs.json`, sets `content-type: application/json`, and finishes, returning `nil, "json_error"` on encode failure or `nil, "json_too_large"` when text exceeds `max_response_bytes`.
- `redirect` sets `location`, picks a 3xx status, and finishes, defaulting to `303` for POST and `302` otherwise, with an explicit status in 300 to 399.
- `cookie` appends one `Set-Cookie` with options `path`, `domain`, `max_age` seconds, `expires` as Unix seconds or date string, `secure`, `http_only`, and `same_site` (`"strict"`, `"lax"`, or `"none"`).
- `send` buffers the body and finishes, bodies above `max_response_bytes` return `nil, "response_too_large"` with a generic `500`, and methods after finishing return `nil, "finished"`.
- A handler returning without finishing a buffered response gets `500`, and returning after starting a stream ends it normally.

### Streaming responses

- `res:write(chunk)` starts the stream, uses chunked coding on HTTP/1.1 without a valid `Content-Length`, and returns `nil, "queue_full"` when the write queue is over its high-water mark or HTTP/2 stream buffer or connection queue pressure exceeds limits.
- `res:drain()` yields the handler until the buffer drains and the write queue has room, and on HTTP/2 it also resumes as peer flow-control windows open and buffered bytes send.
- `res:finish([chunk])` optionally writes a final chunk and ends the stream, and `HEAD`, `1xx`, `204`, and `304` never send a body.

```lua
local server = selenite.http.serve({ port = 8080 })
server:get("/events", function(req, res)
    res:status(200)
    res:header("content-type", "text/plain")
    for _, item in ipairs({ "one", "two" }) do
        while true do
            local ok, err = res:write(item)
            if ok then
                break
            end
            if err ~= "queue_full" then
                return
            end
            res:drain()
        end
    end
    res:finish()
end)
```

### Compression

- `SELENITE_ENABLE_ZLIB` builds zlib support.
  - Response compression is opt-in per server with `compression = true` (default `false`).
  - Request decoding follows the build flag.
- With zlib built, `gzip` and `deflate` request bodies decode into `req.body` before middleware and handlers.
  - `identity` and absent headers pass through.
- Response compression supports `gzip` and `deflate`, preferring `gzip` on equal quality.
  - It skips `HEAD`, `1xx`, `204`, `304`, already encoded responses, `Range`/`206`, `Cache-Control: no-transform`, non-text media, and bodies below `compression_min_bytes` (default `256`).
- Compressed responses set `Content-Encoding`, update `Content-Length`, and add `Vary: Accept-Encoding`.
  - Streams compress chunks with `res:write`/`res:finish` and keep `res:drain()` backpressure.
- A missing `Accept-Encoding` disables compression.
  - Missing identity with no supported coding returns `406`.
- Unknown or multiple request encodings and non-identity encodings without zlib return `415`.
  - `max_body_bytes` caps compressed input and decoded output.
  - Oversized output returns `413` and malformed data returns `400`.
- `req.headers` keeps the original `Content-Encoding` and `req.content_encoding` holds the lowercased coding.
  - WebSocket upgrades follow the same decode and reject rules.

| Status | Condition |
| --- | --- |
| `400` | Malformed gzip or deflate request body |
| `406` | Compression enabled, identity forbidden, no supported coding accepted |
| `413` | Compressed body or decoded output exceeds `max_body_bytes` |
| `415` | Unsupported or multiple `Content-Encoding`, or compressed request without zlib |

### HTTP/2

- Available over TLS with nghttp2 when `http2` is not false, and ALPN advertises `h2` and `http/1.1` while plaintext listeners stay HTTP/1.1 with no h2c.
- Enforces `max_concurrent_streams`, `max_header_list_size`, `max_header_bytes`, `max_headers`, `max_header_name_bytes`, `max_header_value_bytes`, `max_url_bytes`, `max_body_bytes`, and `stream_buffer_bytes`.
- Excess streams are refused without disturbing active streams, oversized request targets return `414`, and oversized headers return `431`.
- Existing connections receive updated `max_concurrent_streams` and `max_header_list_size` limits through `server:configure`.
- Handler timeouts and stream resets cancel only that stream task, while connection errors cancel all stream tasks.
- `close()` and `stop()` stop accepting and send GOAWAY, draining active streams up to `shutdown_timeout_ms`.
- HTTP/3 is unavailable in this build, `http3 = true` returns `nil, "http3_unavailable"`, and no `Alt-Svc` header is emitted.
- 0-RTT, connection migration, server push, and h2c extended CONNECT are unsupported.

### Request framing

- HTTP/1.1 requires exactly one valid `Host` header, and missing or duplicate `Host` returns `400`.
- Malformed headers, conflicting `Content-Length` and `Transfer-Encoding`, invalid chunk framing, and bare CR/LF or NUL bytes return `400`.
- Chunked bodies are decoded and subject to `max_body_bytes`.
- `Expect: 100-continue` is supported, and other expectations return `417`.
- Keep-alive is used when allowed, pipelined requests wait for the current response, and client disconnect cancels the handler task.

### WebSocket upgrade routes

```lua
local server = selenite.http.serve("127.0.0.1", 8080)
server:ws("/socket", {
    on_open = function(socket) end,
    on_message = function(socket, data, binary) end,
    on_close = function(socket) end,
    on_error = function(socket, err) end,
})
```

- Handlers are `on_handshake`, `on_open`, `on_message`, `on_close`, and `on_error`.
- Registering the same path again replaces the existing upgrade route, and passing `nil` or `false` as the handler table removes it.
- The route upgrades the connection and returns a socket with the same methods as `selenite.ws`.
- HTTP/1.1 upgrades and TLS HTTP/2 extended CONNECT are supported, and legacy HTTP/2 Upgrade requests return `400`.
- Invalid upgrades return `400` or `426`.
- The message cap uses the current `max_body_bytes`, and `0` uses the 64 MiB WebSocket fallback.
- See [WebSocket](WebSocket) for handshake authorization.

## Security defaults

- HTTP, WebSocket, and RPC servers bind `127.0.0.1` unless a host is supplied.
- Request bodies cap at `max_body_bytes` and client responses at `max_response_bytes`, both 8 MiB by default.
- Handler and middleware errors hide behind a generic `500` body unless `expose_errors = true`.
- TLS verification defaults to true for `https` and `wss`.
- Redirects are off by default.
  - HTTPS to HTTP downgrades fail, and `redirect_policy = "safe"` refuses cross-host redirects for non-GET and non-HEAD methods.
  - Cross-origin redirects strip caller headers except representation headers.
- Client proxies are off by default.
  - Set `proxy` explicitly.

## Errors

Errors use the shared error table with `code` and `message`.

| Code | Meaning |
| --- | --- |
| `invalid_argument` | Invalid header, URL, userinfo, port, parser option, session option, configure table, or unknown configure key |
| `immutable_option` | `server:configure` receives a startup-only option |
| `closed` | `server:configure` runs after close begins or completes |
| `tls_unavailable` | TLS without TLS support |
| `tls_error` | Bad certificate or key PEM, or TLS handshake failure |
| `http2_unavailable` | `http2 = true` without HTTP/2 support |
| `io_workers_unavailable` | Server `io_workers` exceeds the runtime `io_threads` or inline mode cannot be enabled |
| `http3_unavailable` | HTTP/3 requested when unavailable |
| `response_too_large` | Buffered response exceeds `max_response_bytes` |
| `too_large` | Parser body exceeds the effective limit or JSON input cap |
| `invalid_content_type` | `req:json` content type is missing or not `application/json` |
| `invalid_json` | `req:json` received invalid JSON or an empty body |
| `invalid_form` | `req:form` received a truncated or non-hex percent escape |
| `json_error` | `res:json` encode failure |
| `json_too_large` | Encoded JSON exceeds `max_response_bytes` |
| `finished` | Response method called after finishing |
| `queue_full` | Write queue or HTTP/2 stream buffer pressure reached |
| `reentrant` | `selenite.util.await` called inside a handler |
| `sodium_unavailable` | Sessions without libsodium or `selenite.sodium` |
| `invalid_session_data` | Session data is not JSON-serializable |
| `invalid_state` | Session method called in an invalid state |
| `store_error` | Session store operation failed |

## See also

- [Runtime](Runtime) for the pump and callback model.
- [RPC](RPC) for JSON-RPC over the same HTTP transport.
- [Sodium](Sodium) for the primitives used by session cookie sealing and key derivation.
- [Getting Started](Getting-Started) for zlib build options.
