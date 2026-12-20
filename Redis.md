# Redis

`selenite.redis` is an asynchronous RESP2 and RESP3 client for Redis and Valkey.\
RESP2 is the default, RESP3 is opt-in through `HELLO 3`, and `protocol = "auto"` falls back to RESP2 when `HELLO` is unsupported.\
RESP1 and inline commands are unsupported.

## Connect

```text
selenite.redis.connect(url [, options]) -> client, err
```

- `url` uses `redis`, `rediss`, `valkey`, or `valkeys`.
- `redis` and `valkey` use plaintext and default to port 6379, while `rediss` and `valkeys` require TLS and default to port 6380.
- URLs accept `username:password@host:port/db`, bracketed IPv6 hosts, and percent-encoded credentials.
- `rediss` and `valkeys` require TLS support and otherwise return `nil, "tls_unavailable"`.
- Connecting is asynchronous, so wait for `on_connect` before calling `call`, `subscribe`, or `psubscribe`.

### Options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `username` | string | nil | Redis ACL user name |
| `password` | string | nil | Password, uses the `default` user when `username` is absent |
| `db` | integer | 0 | Database selected with `SELECT` |
| `client_name` | string | nil | Client name set with `CLIENT SETNAME` or `HELLO` |
| `protocol` | integer or string | 2 | `2` for RESP2, `3` for RESP3, or `"auto"` to try RESP3 and fall back to RESP2 |
| `max_reply_bytes` | integer | 8388608 | Maximum bytes for one reply |
| `max_bulk_bytes` | integer | 8388608 | Maximum declared bulk string and line length |
| `max_array_length` | integer | 65536 | Maximum elements in one aggregate and maximum values in one reply |
| `connect_timeout_ms` | integer | 30000 | TCP connect, TLS, and handshake timeout, `0` disables it |
| `command_timeout_ms` | integer | 30000 | Default per-command timeout, `0` disables it |
| `verify_tls` | boolean | true | Verify server certificate for TLS schemes |
| `server_name` | string | host | SNI and certificate host name |
| `ca_pem` | string | nil | Inline PEM CA bundle for TLS, overrides system trust when verifying |
| `cert_pem` | string | nil | Inline PEM client certificate chain for mutual TLS |
| `key_pem` | string | nil | Inline PEM client private key, required with `cert_pem` |
| `reconnect` | boolean | true | Reconnect after unexpected drop once connected |
| `reconnect_delay_ms` | integer | 250 | Exponential backoff base delay |
| `max_reconnect_attempts` | integer | 0 | Attempt limit, `0` means no limit |
| `reconnect_jitter_ms` | integer | 0 | Random jitter per reconnect delay |
| `on_connect` | function | nil | Called with `(self)` after handshake succeeds |
| `on_disconnect` | function | nil | Called with `(self, err)` on unexpected drop |
| `on_reconnect` | function | nil | Called with `(self)` after reconnect and handshake |
| `on_error` | function | nil | Called with `(self, err)` for async errors |

- A `username` without `password` returns `nil, "invalid_argument"`, and a password without a user name authenticates the `default` user.
- A database in the URL path is overridden by `db`, and invalid database paths return `nil, "invalid_argument"`.
- `ca_pem`, `cert_pem`, and `key_pem` require a TLS scheme, and `cert_pem` without `key_pem` returns `nil, "tls_config"`.
- Client TLS material uses inline PEM strings, and Redis options do not read files.
- Reconnect starts after one successful connection, and a failed initial connect does not retry.

### Client methods

```text
client:call(command [, arg1, ...] [, options]) -> request, err
client:subscribe(channel [, options]) -> subscription, err
client:psubscribe(pattern [, options]) -> subscription, err
client:close() -> boolean
client:id() -> integer
client:is_connected() -> boolean
client:status() -> string
```

- `call`, `subscribe`, and `psubscribe` return `nil, "not_connected"` until `on_connect` fires and `nil, "closed"` after close.
- `close` is idempotent, closes every subscription connection, and fails in-flight commands with `connection_closed`.
- `status` returns `"connecting"`, `"connected"`, or `"closed"`.

## Commands

```lua
local request = client:call("SET", "greeting", "hello", { timeout_ms = 2000 })
local result, err = selenite.util.await(function()
    return request:await()
end, 5.0)
```

- `command` and arguments are strings or numbers, and non-string values return `nil, "invalid_argument"`.
- A trailing table is parsed as options, so Redis arguments cannot be Lua tables.
- Pipelining follows Redis FIFO reply order, and commands are sent as RESP arrays of bulk strings in both protocol versions.
- Commands are never retried automatically, and an in-flight command fails with `connection_closed` when the connection drops.
- A command timeout settles the request with `timeout` and closes the connection so later replies stay aligned before reconnect.

### Call options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `timeout_ms` | integer | `command_timeout_ms` | Per-command timeout, `0` disables it |
| `on_response` | function | nil | Called with `(value)` when the reply arrives |
| `on_error` | function | nil | Called with `(err)` when the command fails |

### Request methods

```text
request:await() -> value, err
request:on_response(fn) -> request
request:on_error(fn) -> request
request:cancel() -> boolean
request:id() -> integer
```

- `await` yields a continuation for `selenite.util.await` or a coroutine task.
- `on_response` and `on_error` set or clear callbacks, and passing `nil` or `false` clears them.
- An error callback receives an error table, and a response callback receives `nil, err` when only `on_response` is set.
- `cancel` stops waiting for the reply, while the reply frame is still consumed to keep the connection aligned.
- A pending command beyond 4096 queued commands returns `nil, "queue_full"`.

## Reply mapping

| RESP type | Lua value |
| --- | --- |
| Simple string, bulk string, big number | string |
| Verbatim string | string payload without the format prefix |
| Integer within 9007199254740992 of zero | number |
| Integer outside the exact range | decimal string |
| Double | number |
| Boolean | boolean |
| Null, null bulk string, null array | nil |
| Array, set, push | array table |
| Map | table keyed by map keys |
| Error reply | error table |
| Attribute | parsed and discarded |

- Top-level error replies return `nil, err` where `err.code` is `"redis_error"`, `err.message` holds the server text, and `err.redis_code` holds the first server token such as `ERR` or `WRONGTYPE`.
- Nested errors inside arrays or maps appear as the same error table.
- Set ordering is not preserved, and map keys use Lua table semantics.
- RESP3 attributes are consumed before the value they annotate and are not exposed.
- Streamed strings and streamed aggregates return `protocol_error`, matching Valkey exclusions.
- RESP3 maps decode to keyed tables while RESP2 replies keep array pairs, so reply shapes differ by negotiated protocol.

## Subscriptions

```lua
local subscription = client:subscribe("updates", {
    on_message = function(self, channel, payload, meta)
        print(channel, payload, meta.pattern)
    end,
    on_error = function(self, err)
        print(err.code, err.message)
    end,
})
```

### Subscribe options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `on_message` | function | nil | Called with `(self, channel, payload, meta)` for each message |
| `on_error` | function | nil | Called with `(self, err)` for subscription connection errors |

- Each subscription opens a dedicated connection, so RESP2 subscribe mode never blocks normal commands on the client connection.
- `message` deliveries pass the channel and payload, and `psubscribe` deliveries also set `meta.pattern`.
- Unsubscribing closes the subscription connection instead of sending `UNSUBSCRIBE`.
- Subscription reconnect repeats the handshake and resends `SUBSCRIBE` or `PSUBSCRIBE` after a drop.
- RESP3 push frames deliver subscription messages, and unknown push frames are ignored.

`meta` is a table with:

| Field | Type | Meaning |
| --- | --- | --- |
| `pattern` | string | Matched pattern for `psubscribe`, absent for `subscribe` |

### Subscription methods

```text
subscription:on_message(fn) -> subscription
subscription:on_error(fn) -> subscription
subscription:unsubscribe() -> boolean
subscription:close() -> boolean
subscription:id() -> integer
```

- `unsubscribe` and `close` are aliases, the first call returns `true`, and later calls return `false`.
- Clearing a callback passes `nil` or `false` and returns the subscription.

## Complete example

```lua
local client = selenite.redis.connect("redis://127.0.0.1:6379/0", {
    protocol = 3,
    on_error = function(self, err)
        print(err.code, err.message)
    end,
})

local deadline = selenite.util.now() + 5.0
while not client:is_connected() and selenite.util.now() < deadline do
    selenite.runtime()
    selenite.util.sleep(0.01)
end

local value, set_err = selenite.util.await(function()
    local set_request = client:call("SET", "greeting", "hello")
    return set_request:await()
end, 5.0)

local result, get_err = selenite.util.await(function()
    local get_request = client:call("GET", "greeting")
    return get_request:await()
end, 5.0)

local subscription = client:subscribe("updates", {
    on_message = function(sub, channel, payload, meta)
        print(channel, payload)
    end,
})

local listen_deadline = selenite.util.now() + 1.0
while selenite.util.now() < listen_deadline do
    selenite.runtime()
    selenite.util.sleep(0.01)
end

subscription:unsubscribe()
client:close()
```

## Errors

| Code | Extra | Meaning |
| --- | --- | --- |
| `invalid_argument` | nil | Bad URL, option, or command argument |
| `not_connected` | nil | Command or subscribe before connect |
| `closed` | nil | Client or request handle is closed |
| `tls_unavailable`, `tls_config`, `tls_error` | nil | TLS support, option, or handshake failure |
| `dns_error`, `connect_error` | nil | Host resolution or TCP connect failure |
| `auth_error` | nil | `AUTH` or `HELLO` authentication failure |
| `protocol_error` | nil | Malformed, oversized, or unsupported RESP frame or handshake failure |
| `redis_error` | `redis_code` | Server error reply |
| `connection_closed` | nil | Connection dropped, in-flight command failed |
| `timeout` | nil | Connect handshake or command timeout |
| `queue_full` | nil | Pending command limit reached |
| `reconnect_exhausted` | nil | Reconnect attempts exhausted |
| `internal` | nil | Runtime or internal failure |

`redis_code` is the first token of the server error, such as `ERR`, `WRONGTYPE`, `WRONGPASS`, `NOAUTH`, or `MOVED`.

## Limits and security

- `max_reply_bytes` caps each parsed reply and rejects larger buffers with `protocol_error`.
- `max_bulk_bytes` caps declared bulk strings, blob errors, verbatim strings, and protocol lines before allocation.
- `max_array_length` caps aggregate element counts and total values in one reply, and nesting is limited to 64 levels.
- Commands larger than 64 MiB return `nil, "invalid_argument"`.
- The parser rejects malformed lengths, integers, CRLF framing, unknown type bytes, and streamed types.
- TLS verification defaults to true using `ca_pem` when provided or the system trust store including Windows ROOT and CA stores otherwise, and `verify_tls = false` disables chain and hostname verification.
- `protocol_error`, `auth_error`, `tls_error`, `tls_config`, `tls_unavailable`, and `internal` do not reconnect.
- Redis Cluster and Sentinel redirection, Unix domain sockets, RESP3 client-side caching and tracking, blocking command cancellation, and a RESP server are not implemented.
- Redis and Valkey share the same RESP2 and RESP3 wire behavior apart from Valkey streamed type exclusions.

## Threading and lifecycle

- Callbacks run only on the owner thread inside `selenite.runtime()`, never before the next call.
- `call`, `subscribe`, and `psubscribe` return before the socket write completes.
- Reconnect and subscription resubscribe run automatically after a dropped connection.
- Request timeouts close the connection to keep the FIFO reply queue aligned before reconnect.
- `close` stops the client, closes subscription connections, and releases callbacks on the owner thread.

## See also

- [NATS](NATS) for the pub/sub and request client pattern.
- [MQ](MQ) for the MQTT client with reconnect and subscriptions.
- [Buffer](Buffer) for binary value handling.
- [Runtime](Runtime) for callback and close rules.
