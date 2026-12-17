# NATS

`selenite.nats` is an asynchronous NATS client.\
It implements the NATS core protocol plus a JetStream subset and a KV subset.\
NATS is not MQTT: it uses subjects, queue groups, request/reply, and JetStream rather than MQTT topics, QoS, and retained messages, and the modules stay separate.

## Connect

```text
selenite.nats.connect(url [, options]) -> client, err
```

- `url` uses `nats://` or `tls://`, with default port 4222.
- `tls://` requires TLS support and otherwise returns `nil, "tls_unavailable"`.
- Connecting is asynchronous, wait for `on_connect` before publishing, subscribing, or requesting.

### Options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `name` | string | nil | Client name in `CONNECT` |
| `user` | string | nil | User name |
| `pass` | string | nil | Password |
| `token` | string | nil | Token auth |
| `inbox_prefix` | string | `_INBOX` | Request inbox prefix |
| `server_name` | string | host | SNI and certificate host name for `tls://` |
| `verify_tls` | boolean | true | Verify the server certificate for `tls://` |
| `ca_pem` | string | nil | Inline PEM CA bundle for `tls://` |
| `cert_pem` | string | nil | Inline PEM client certificate chain for mutual TLS |
| `key_pem` | string | nil | Inline PEM client private key, required with `cert_pem` |
| `max_incoming_bytes` | integer | 8388608 | Local cap on an inbound `MSG` or `HMSG` |
| `connect_timeout_ms` | integer | 30000 | Connection and `INFO` wait |
| `reconnect` | boolean | true | Reconnect after an unexpected drop |
| `reconnect_delay_ms` | integer | 250 | Base delay for exponential backoff |
| `max_reconnect_attempts` | integer | 0 | Attempt limit, `0` means no limit |
| `reconnect_jitter_ms` | integer | 0 | Random jitter per reconnect delay |
| `on_connect` | function | nil | Called with `(self)` after `CONNECT` is accepted |
| `on_disconnect` | function | nil | Called with `(self, err)` on a dropped connection |
| `on_reconnect` | function | nil | Called with `(self)` after reconnect and resubscribe |
| `on_error` | function | nil | Called with `(self, err)` for asynchronous errors |

The inbound cap is `min(max_incoming_bytes, server max_payload)`, and nkey/JWT authentication is not implemented.

### Client methods

```text
client:publish(subject, payload [, options]) -> boolean, err
client:subscribe(subject [, options]) -> subscription
client:request(subject, payload [, options]) -> request
client:flush([options]) -> flush
client:jetstream([options]) -> js
client:kv(bucket [, options]) -> kv
client:close() -> boolean
client:id() -> integer
client:is_connected() -> boolean
client:status() -> string
```

- `publish`, `subscribe`, `request`, and `flush` return `nil, "not_connected"` until `on_connect` fires.
- `status()` returns `"connecting"`, `"connected"`, or `"closed"`.
- After reconnect, active subscriptions resend and `on_reconnect` fires.

## Publish

```lua
local ok, err = client:publish("orders.created", "{\"id\":42}", { reply = "orders.reply" })
```

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `reply` | string | nil | Reply subject |
| `headers` | table | nil | String key/value headers, sent with `HPUB` |
| `flush` | boolean | false | Send a `PING` after the publish |

- The payload plus headers must fit the server `max_payload` in `INFO`, otherwise `nil, "invalid_argument"` is returned.
- Header names must be RFC-style tokens and values reject CR, LF, and control bytes, an invalid header returns `nil, "invalid_argument"`.

## Subscribe

```lua
local subscription = client:subscribe("orders.*", {
    queue = "workers",
    on_message = function(self, msg)
        print(msg.subject, #msg.data)
    end,
})
```

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `queue` | string | nil | Queue group |
| `on_message` | function | nil | Called with `(self, msg)` |

- Wildcards `*` and `>` follow NATS subject rules, headers use `HPUB` on publish and `HMSG` on delivery, and a message table has `subject`, `reply`, `data`, and `headers` (empty when none were sent).

```text
subscription:on_message(fn) -> subscription
subscription:unsubscribe([max_msgs]) -> boolean
subscription:close() -> boolean
subscription:id() -> integer
```

- `unsubscribe(max_msgs)` sends `UNSUB <sid> <max>` for auto-unsubscribe, and `close` is an alias for unsubscribe.

## Request and reply

```text
client:request(subject, payload [, options]) -> request
request:on_response(fn) -> request
request:on_error(fn) -> request
request:await() -> response, err
request:close() -> boolean
request:cancel() -> boolean
request:id() -> integer
```

- `request` options are `timeout_ms` (default 5000), and `request` creates an inbox, subscribes with auto-unsubscribe after one message, and publishes to the target with the inbox as reply subject.
- Inbox tokens come from a CSPRNG, the response table matches a message table, and `await()` uses the yield-thunk pattern driven by `selenite.util.await`.

```lua
local response, err = selenite.util.await(function()
    local request = client:request("orders.lookup", "42", { timeout_ms = 2000 })
    return request:await()
end, 5.0)
```

## Flush

```text
client:flush([options]) -> flush
flush:on_response(fn) -> flush
flush:on_error(fn) -> flush
flush:await() -> boolean, err
flush:close() -> boolean
flush:id() -> integer
```

- `flush` sends `PING` and completes on `PONG`, with `on_response` and `on_error` options, and `flush:await()` returns `true` or `nil, err`.

## JetStream

```text
selenite.nats.jetstream(client [, options]) -> js
```

The `timeout_ms` option defaults to 5000.

```text
js:stream_create(config) -> table, err
js:stream_info(name) -> table, err
js:stream_list() -> table, err
js:stream_update(config) -> table, err
js:stream_names() -> names, err
js:stream_delete(name) -> table, err
js:stream_purge(name [, options]) -> table, err
js:publish(subject, payload [, options]) -> puback, err
js:consumer_create(stream, config) -> table, err
js:consumer_info(stream, name) -> table, err
js:consumer_delete(stream, name) -> table, err
js:consumer_names(stream) -> names, err
js:pull(stream, consumer [, options]) -> messages, err
js:id() -> integer
```

- JetStream request methods yield until the JSON request/reply completes, call them inside `selenite.util.await` or a scheduler that pumps `selenite.runtime()`, and `js:id()` returns immediately.
- `stream_create` and `stream_update` forward the table as JSON to `$JS.API.STREAM.CREATE.<name>` and `$JS.API.STREAM.UPDATE.<name>`, with `config.name` required.
- `stream_names` returns an array of stream names, `consumer_names(stream)` returns an array of consumer names, and `stream_purge(name [, options])` forwards an optional table as the purge body.
- `consumer_create` forwards the table as JSON to `$JS.API.CONSUMER.CREATE.<stream>[.<name>]`, with the name from `config.name` or `config.durable_name`.
- `js:publish` returns the JetStream publish acknowledgement table.
- `js:pull` options are `batch` (default 1, capped at 1000), `timeout_ms`, `expires_ms`, and `no_wait`, and it returns an array of message userdata with `subject`, `payload`, `reply`, `headers`, `ack()`, and `nack()`.
  - `ack()` publishes `+ACK` and `nack()` publishes `-NAK`, both returning `true` or `nil, err` when the message has no reply subject or the client is closed.

```lua
local js = selenite.nats.jetstream(client, { timeout_ms = 5000 })
local messages = selenite.util.await(function()
    return js:pull("ORDERS", "worker", { batch = 10, expires_ms = 1000 })
end, 5.0)

for _, msg in ipairs(messages or {}) do
    msg:ack()
end
```

## KV

```text
selenite.nats.kv(client, bucket [, options]) -> kv
```

The `timeout_ms` option defaults to 5000, and the stream name is `KV_<bucket>`.\
All KV operations except `bucket()` and `id()` yield the calling coroutine like JetStream methods.

```text
kv:bucket() -> string
kv:put(key, value) -> revision, err
kv:get(key) -> value, revision
kv:delete(key) -> revision, err
kv:revision(key) -> revision, err
kv:keys([filter]) -> keys, err
kv:cas(key, value, revision) -> revision, err
kv:purge(key) -> revision, err
kv:history(key) -> entries, err
kv:id() -> integer
```

- `put` writes the value and returns its revision, `delete` writes a delete marker and returns the revision, and `purge` removes key and history and returns the revision.
- `get` returns value and revision, or `nil, err` with `not_found` for a missing, deleted, or purged key, and `revision` returns the current revision or `not_found`.
- `keys([filter])` returns sorted deduplicated live keys, and the filter defaults to `>`.
- `cas` writes only when the revision matches, returning the new revision or `nil, err` with `api_error` on conflict.
- `history` returns entries with `key`, `value`, `revision`, and `operation`, or `nil, err` with `not_found`.

```lua
local kv = selenite.nats.kv(client, "sessions")
local revision = selenite.util.await(function()
    return kv:put("alice", "token-1")
end, 5.0)
```

## Errors

NATS uses the shared error table with `module = "nats"` and a handle id where applicable.

| Code | Meaning |
| --- | --- |
| `invalid_argument` | Bad URL, subject, bucket, JSON, header, or payload size |
| `not_connected` | Client is not connected |
| `closed` | Client, request, flush, or message handle is closed |
| `timeout` | Connect or request timeout |
| `connection_closed` | Connection ended |
| `connect_error`, `dns_error` | Connection or resolution failure |
| `tls_unavailable`, `tls_error`, `tls_config` | TLS gating or handshake failure |
| `protocol_error` | Malformed frame, control line, or oversized inbound message |
| `nats_error` | Server-reported `-ERR` |
| `api_error` | JetStream HTTP-style error status, including CAS conflict |
| `invalid_response` | JetStream response was not valid JSON |
| `not_found` | KV key missing, deleted, purged, or history empty |
| `no_reply` | JetStream message has no reply subject for ack or nack |
| `reconnect_exhausted` | Reconnect attempts exhausted |

## Threading and lifecycle

- Callbacks run only on the owner thread inside `selenite.runtime()`.
- `PING` is answered automatically, messages and errors deliver on the owner thread, unknown or closed subscriptions drop events, and requests settle on the first response or timeout.
- `close` stops the client, discards queued inbound events, and releases callbacks on the owner thread.

## Limits

- Inbound `MSG` and `HMSG` sizes cap at `min(server max_payload, max_incoming_bytes)`, and oversized frames close the connection with `protocol_error`.
- Control lines are capped, `HMSG` validates header size, and header names and values validate before `HPUB`.
- Reconnect uses exponential backoff with automatic resubscribe, while `reconnect = false` disables it.
- Auth supports user/password and token only, and nkey/JWT is not implemented.
- JetStream is a subset of streams, consumers, publish acks, name listing, purge, and pull consumption, without push consumers, durable helpers, or full admin coverage.
- KV supports put, get, delete, revision, keys, compare-and-swap, purge, and history, without watchers or object store.
- TLS options are `verify_tls`, `server_name`, `ca_pem`, `cert_pem`, and `key_pem`, using inline PEM with no file reads.
- TLS PEM on a plaintext URL, or `cert_pem` without `key_pem`, returns `tls_config`.

## See also

- [MQ](MQ) for MQTT, a different messaging protocol.
- [Runtime](Runtime) for the queue and callback model.
