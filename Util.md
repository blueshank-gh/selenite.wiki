# Utilities

`selenite.util` contains the clock, sleep, UUID, URL, address resolution, and coroutine await helpers.\
All functions run on the owner thread.

## now

```text
selenite.util.now() -> number
```

Returns monotonic time in seconds for deadlines and elapsed-time checks, not wall-clock dates.

## sleep

```text
selenite.util.sleep(seconds) -> nil
```

Blocks the calling thread, and negative values count as zero.\
Use it only in a standalone host loop, never inside a runtime callback, and prefer the host frame or timer in engine hosts.

```lua
local deadline = selenite.util.now() + 2.0
while selenite.util.now() < deadline do
    selenite.runtime()
    selenite.util.sleep(0.005)
end
```

## promise

```text
selenite.util.promise(executor [, options]) -> promise
```

Creates a promise whose executor runs as a coroutine task on the next `selenite.runtime()` drain.\
The executor may use `:await()` on handles and promises, and it must not call `selenite.util.await` inside.\
It receives one resolver, `resolve(value, err)`.

```lua
local p = selenite.util.promise(function(resolve)
    local request = selenite.http.get(url)
    local response, err = request:await()
    if err then
        return resolve(false, err)
    end
    return response.body
end)

local data, err = selenite.util.await(p, 5.0)
```

- `err ~= nil` rejects with `err`, `err == nil` fulfills with `value`, and `resolve(nil, err)` and `resolve(false, err)` both reject with the first value as a placeholder.
- `resolve` returns `true` on settle and `false` when already settled, and executor returns use the same convention while returns after `resolve` are ignored.
- A promise stores one value, so use a table for multiple values.
- Returning or resolving another promise adopts its result, and adoption cycles reject with `invalid_argument`.
- A thrown error rejects with `{ code = "lua_error", message = ..., traceback = ... }`.
- `cancel` does not stop underlying transport work.

Options:

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `timeout` | number | nil | Seconds, rejects with `{ code = "timeout", ... }` |
| `timeout_ms` | number | nil | Milliseconds when `timeout` is absent |
| `on_result` | function | nil | Called with `value` on fulfillment |
| `on_error` | function | nil | Called with `err` on rejection |
| `on_settle` | function | nil | Called with `value, err` on settlement |

A numeric second argument is accepted as timeout seconds.

Promise methods:

```text
p:await() -> value, err
p:cancel() -> boolean
p:is_settled() -> boolean
p:is_pending() -> boolean
p:on_result(fn) -> promise
p:on_error(fn) -> promise
p:on_settle(fn) -> promise
```

- `p:await()` yields the calling task, returns `value, err`, and never throws into the coroutine.
- Outside a task or handler, use `selenite.util.await(p [, timeout])`.
- `p:cancel()` settles a pending promise with `{ code = "cancelled", ... }` and returns true when it settled it.
- Promise callbacks run only inside `selenite.runtime()`.
- Awaiting, adopting, or attaching `on_error`/`on_settle` marks a rejection handled, and unhandled rejections report once through the runtime error queue with source `promise`.

## await

```text
selenite.util.await(fn [, timeout]) -> ...
selenite.util.await(promise [, timeout]) -> value, err
```

The function form runs `fn` in a new coroutine, pumps `selenite.runtime()`, and waits on runtime work while suspended, then returns the coroutine's results.

```lua
local response, err = selenite.util.await(function()
    local request = selenite.http.get("http://127.0.0.1:8080/health")
    return request:await()
end, 5.0)
```

- A finished coroutine returns its values, a raised error returns `nil, message, traceback`, and a timeout returns `nil, "timeout"`.
- A non-function returns `nil, "invalid_argument"`, a runtime callback call returns `nil, "reentrant"`, and a non-scheduler yield returns `nil, "invalid yield"`.
- The timeout is in seconds and covers waiting and pumping, and a missing timeout means no deadline.

The promise form waits for a promise handle and returns its `value, err`.

- An already-settled promise returns immediately, and waiting marks it handled.
- A timeout returns `nil` with `{ code = "timeout", message = "await timeout" }` and stops waiting without settling the promise.
- Invalid timeout values return `nil, "invalid_argument"`.
- Inside a task or HTTP handler `await` remains reentrant, use `p:await()` instead.

## uuid

```text
selenite.util.uuid() -> string
```

Returns a random lowercase UUID v4 string from the operating system CSPRNG, or `nil` plus an error table with code `internal` when no secure random source is available.

```lua
local id = selenite.util.uuid()
```

## url.parse

```text
selenite.util.url.parse(url) -> table, err
```

Parses an absolute URL into a table:

| Field | Type | Meaning |
| --- | --- | --- |
| `scheme` | string | URL scheme |
| `host` | string | Host or IP literal |
| `port` | integer | Port, or nil when absent |
| `path` | string | Path, possibly empty |
| `query` | string | Raw query string, or nil when absent |
| `fragment` | string | Fragment, or nil when absent |
| `userinfo` | string | User info, only present when supplied |
| `parameters` | table | Parsed query parameters |

Parse failures return `nil, err` with code `invalid_argument`.

```lua
local parsed = selenite.util.url.parse("https://example.com:8443/a/b?x=1#top")
print(parsed.scheme, parsed.host, parsed.port, parsed.parameters.x)
```

## url.encode and url.decode

```text
selenite.util.url.encode(value) -> string, err
selenite.util.url.decode(value) -> string, err
```

- `url.encode` percent-encodes every byte outside the RFC 3986 unreserved set (`A-Z`, `a-z`, `0-9`, `-`, `_`, `.`, `~`), and it returns uppercase hex escapes.
- `url.decode` decodes percent escapes and returns `nil` plus an error table with code `invalid_argument` for a malformed escape.
- Neither function converts `+` to a space.

```lua
local encoded = selenite.util.url.encode("a b/c")
local decoded = selenite.util.url.decode(encoded)
```

## address.resolve

```text
selenite.util.address.resolve(host [, options]) -> addresses, err
```

- Resolves `host` to a deduplicated array of numeric address strings.
- The call is synchronous and blocks the calling thread, so do not call it inside a runtime callback for a slow host.
- Failure returns `nil` plus an error table with code `invalid_argument`, `dns_error`, or `internal`.

Options:

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `family` | string | `"any"` | `"inet"` for IPv4, `"inet6"` for IPv6, or `"any"` |

```lua
local addresses = selenite.util.address.resolve("localhost", { family = "inet" })
print(addresses[1])
```

## Errors

Utilities use the shared error table with `module = "util"`, except `await`, `promise`, and promise rejection values:

| Code | Meaning |
| --- | --- |
| `invalid_argument` | Bad argument, URL, family, or percent escape |
| `dns_error` | Host resolution failed |
| `internal` | Random source or socket subsystem unavailable |

`selenite.util.await` function form returns `nil, "timeout"`, `nil, "invalid_argument"`, `nil, "reentrant"`, or `nil, "invalid yield"` as plain strings.\
`selenite.util.promise` returns `nil, "invalid_argument"` for immediate constructor failures and rejects promises with Selenite error tables.\
Promise executor and callback errors use runtime error source `promise`.

## See also

- [Runtime](Runtime) for the pump contract.
- [HTTP](HTTP), [RPC](RPC), [NATS](NATS), and [Redis](Redis) for awaitable handles.
- [Codecs](Codecs) for JSON, XML, hex, and base64.
