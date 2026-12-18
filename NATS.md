# NATS

`selenite.nats` is an asynchronous NATS client with core protocol, JetStream, KV, and object store support.\
It uses subjects, queue groups, request/reply, and JetStream instead of MQTT topics, QoS, and retained messages.

## Connect

```text
selenite.nats.connect(url [, options]) -> client, err
```

- `url` uses `nats://` or `tls://`, with default port 4222.
- `tls://` requires TLS support and otherwise returns `nil, "tls_unavailable"`.
- Connecting is asynchronous, so wait for `on_connect` before publishing, subscribing, or requesting.

### Options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `name` | string | nil | Client name in `CONNECT` |
| `user` | string | nil | User name |
| `pass` | string | nil | Password |
| `token` | string | nil | Token auth |
| `seed` | string | nil | Inline user NKey seed for NKey or JWT auth |
| `nkey` | string | nil | Public user NKey, optional with `seed` and validated against it |
| `jwt` | string | nil | Inline user JWT for JWT auth, requires `seed` |
| `creds` | string | nil | Inline credentials text containing a user JWT and NKey seed |
| `inbox_prefix` | string | `_INBOX` | Request inbox prefix |
| `server_name` | string | host | SNI and certificate host name for `tls://` |
| `verify_tls` | boolean | true | Verify the server certificate for `tls://` |
| `ca_pem` | string | nil | Inline PEM CA bundle for `tls://`, overrides system trust when verifying |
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

The inbound cap is `min(max_incoming_bytes, server max_payload)`.\
Without `ca_pem`, `verify_tls = true` uses the system trust store including the Windows ROOT and CA stores.\
NKey and JWT authentication use inline user seeds and JWTs, sign the server `nonce` with Ed25519, and send `nkey` or `jwt` plus `sig` in `CONNECT`.\
Seeds validate against NKeys prefix and CRC16 rules, and `creds` accepts standard NATS credentials text without reading files.

### Client methods

```text
client:publish(subject, payload [, options]) -> boolean, err
client:subscribe(subject [, options]) -> subscription
client:request(subject, payload [, options]) -> request
client:flush([options]) -> flush
client:jetstream([options]) -> js
client:kv(bucket [, options]) -> kv
client:object_store(bucket [, options]) -> obj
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
- Header names must be RFC-style tokens and values reject CR, LF, and control bytes.
- An invalid header returns `nil, "invalid_argument"`.

## Subscribe

```lua
local subscription = client:subscribe("orders.*", {
    queue = "workers",
    on_message = function(self, msg)
        print(msg.subject, #msg.data, msg.headers["X-Trace"])
    end,
})
```

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `queue` | string | nil | Queue group |
| `on_message` | function | nil | Called with `(self, msg)` |

- Wildcards `*` and `>` follow NATS subject rules, and headers use `HPUB` on publish and `HMSG` on delivery.
- The callback receives `(self, msg)`, where `msg` has `subject`, `reply`, `data`, `headers` (empty when none were sent), and `status`.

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
- Passing `nil` or `false` to `on_response` or `on_error` clears that callback.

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
- Passing `nil` or `false` to `on_response` or `on_error` clears that callback.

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
js:consumer_list(stream) -> table, err
js:durable(stream, name [, config]) -> table, err
js:consume(stream, consumer [, options]) -> subscription, err
js:stream_get_message(stream, seq_or_options [, options]) -> table, err
js:stream_delete_message(stream, seq [, options]) -> table, err
js:request(subject, payload [, options]) -> table, err
js:pull(stream, consumer [, options]) -> messages, err
js:id() -> integer
```

- JetStream request methods yield until the JSON request/reply completes, so call them inside `selenite.util.await` or a scheduler that pumps `selenite.runtime()`.
- `js:id()` returns immediately.
- `stream_create` and `stream_update` forward the table as JSON to `$JS.API.STREAM.CREATE.<name>` and `$JS.API.STREAM.UPDATE.<name>`, with `config.name` required.
- `stream_names` returns an array of stream names, and `consumer_names(stream)` returns an array of consumer names.
- `stream_purge(name [, options])` forwards an optional table as the purge body.
- `consumer_create` forwards the table as JSON to `$JS.API.CONSUMER.CREATE.<stream>[.<name>]`, with the name from `config.name` or `config.durable_name`.
- `js:publish` returns the JetStream publish acknowledgement table.
- `js:consume(stream, consumer [, options])` subscribes to a push consumer and yields a subscription.
  - Without `config` it reads `deliver_subject` from the existing consumer.
  - With `config` it creates a push consumer named `consumer` and generates an inbox deliver subject unless one is supplied.
  - `msg` is a JetStream message userdata with `subject`, `payload`, `reply`, `headers`, `ack()`, and `nack()`.
- `js:durable(stream, name [, config])` is a helper for `consumer_create` that sets `durable_name` and `name` to `name` and merges optional configuration.
- `js:consumer_list` returns the raw consumer list response.
- `js:stream_get_message` accepts a sequence number or request table and returns the raw stream message response.
- `js:stream_delete_message` deletes by sequence with an optional `no_erase` flag.
- `js:request(subject, payload [, options])` sends an arbitrary JetStream API request with a table or string payload and decodes the JSON response, covering admin endpoints not wrapped by dedicated methods.
- `js:pull` returns an array of message userdata with `subject`, `payload`, `reply`, `headers`, `ack()`, and `nack()`.
  - `ack()` publishes `+ACK` and `nack()` publishes `-NAK`, and both return `true` or `nil, err` when the message has no reply subject or the client is closed.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `on_message` | function | nil | `js:consume` callback `(self, msg)` |
| `queue` | string | nil | `js:consume` queue group |
| `deliver_subject` | string | generated | `js:consume` delivery subject |
| `config` | table | nil | `js:consume` push consumer configuration |
| `batch` | integer | 1 | `js:pull` message limit, capped at 1000 |
| `timeout_ms` | integer | 5000 | Request timeout |
| `expires_ms` | integer | timeout | `js:pull` expiration |
| `no_wait` | boolean | false | `js:pull` no-wait flag |
| `no_erase` | boolean | false | `js:stream_delete_message` no-erase flag |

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
All KV operations except `bucket()`, `id()`, and `watch()` yield the calling coroutine like JetStream methods.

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
kv:watch([pattern [, options]]) -> watch
kv:id() -> integer
```

- `put` writes the value and returns its revision, `delete` writes a delete marker and returns the revision, and `purge` removes key and history and returns the revision.
- `get` returns value and revision, or `nil, err` with `not_found` for a missing, deleted, or purged key, and `revision` returns the current revision or `not_found`.
- `keys([filter])` returns sorted deduplicated live keys, and the filter defaults to `>`.
- `cas` writes only when the revision matches, returning the new revision or `nil, err` with `api_error` on conflict.
- `history` returns entries with `key`, `value`, `revision`, and `operation`, or `nil, err` with `not_found`.
- `watch([pattern [, options]])` subscribes to `$KV.<bucket>.<pattern>` for live changes and returns a subscription-like handle with `on_message(fn)`, `unsubscribe()`, `close()`, and `id()`.
  - The callback receives `(watch, entry)` where `entry` has `key`, `value`, `revision`, and `operation` (`PUT`, `DEL`, or `PURGE`).
  - `revision` comes from the `Nats-Sequence` header when present and is `0` otherwise.
  - Options include `on_message` and `queue`.
  - Watchers do not replay existing history, so use `keys` and `get` for a snapshot.

```lua
local kv = selenite.nats.kv(client, "sessions")
local revision = selenite.util.await(function()
    return kv:put("alice", "token-1")
end, 5.0)
```

## Object store

```text
selenite.nats.object_store(client, bucket [, options]) -> obj
client:object_store(bucket [, options]) -> obj
```

The `timeout_ms` option defaults to 5000, `chunk_size` defaults to 131072, and the stream name is `OBJ_<bucket>`.\
All object operations except `bucket()` and `id()` yield like JetStream and KV operations.

```text
obj:create([config]) -> table, err
obj:bucket() -> string
obj:put(name, data [, options]) -> info, err
obj:get(name [, options]) -> data, info
obj:info(name [, options]) -> info, err
obj:delete(name [, options]) -> info, err
obj:list([options]) -> entries, err
obj:id() -> integer
```

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `timeout_ms` | integer | 5000 | Object store request timeout |
| `chunk_size` | integer | 131072 | Object chunk size |
| `description` | string | nil | Object description for `put` |
| `headers` | table | nil | Object headers for `put`, with string values or string arrays |
| `metadata` | table | nil | User metadata for `put` |
| `show_deleted` | boolean | false | Include deleted metadata in `get`, `info`, or `list` |

- `create` creates the backing stream with subjects `$O.<bucket>.C.>` and `$O.<bucket>.M.>`, `allow_rollup_hdrs`, `allow_direct`, and `discard = "new"`, merging any config table overrides.
- `put` writes `data` in `chunk_size` chunks under `$O.<bucket>.C.<nuid>` and stores JSON metadata under the base64url-encoded `$O.<bucket>.M.<name>` subject with a `Nats-Rollup: sub` header.
- `put` options are `chunk_size`, `description`, `headers`, and `metadata`.
- `info` returns metadata with `name`, `bucket`, `nuid`, `size`, `chunks`, `digest`, `deleted`, and optional metadata fields.
- `info` includes `mtime` when the server provides the message time.
- `get` returns `data, info` by reading metadata and chunks through a transient consumer.
  - Missing or deleted objects return `nil, err` with `not_found`.
  - Pass `{ show_deleted = true }` to inspect deleted metadata in `get`, `info`, or `list`.
- `delete` writes a deleted metadata record and purges the object chunk subject.
- `list` returns metadata entries for live objects, or all entries with `show_deleted = true`.

```lua
local obj = selenite.nats.object_store(client, "assets")
selenite.util.await(function()
    obj:create()
    obj:put("readme.txt", "hello object store")
    local data = obj:get("readme.txt")
    return data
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
| `crypto_unavailable` | NKey/JWT auth requested without libsodium or OpenSSL |
| `protocol_error` | Malformed frame, control line, or oversized inbound message |
| `nats_error` | Server-reported `-ERR` |
| `api_error` | JetStream HTTP-style error status, including CAS conflict |
| `invalid_response` | JetStream response was not valid JSON |
| `not_found` | KV key or object missing, deleted, or purged, or history empty |
| `no_reply` | JetStream message has no reply subject for ack or nack |
| `internal`, `internal_error` | Internal operation failure |
| `reconnect_exhausted` | Reconnect attempts exhausted |

## Threading and lifecycle

- Callbacks run only on the owner thread inside `selenite.runtime()`.
- `PING` is answered automatically, messages and errors deliver on the owner thread, unknown or closed subscriptions drop events, and requests settle on the first response or timeout.
- `close` stops the client, discards queued inbound events, and releases callbacks on the owner thread.

## Limits

- Inbound messages cap at `min(server max_payload, max_incoming_bytes)`, oversized frames close with `protocol_error`, control lines are capped, and reconnect uses exponential backoff.
- Auth supports user/password, token, and inline NKey/JWT or credentials, and Ed25519 signing requires libsodium or OpenSSL.
- JetStream, KV, and object store implement the documented subsets without typed wrappers for every admin endpoint, historical KV watchers, object links, metadata updates, sealing, or chunk cleanup on overwrite.
- Object data caps at 512 MiB and 100000 chunks, and metadata is verified against the stored size and SHA-256 digest on `get`.
- TLS options use inline PEM only, and invalid combinations return `tls_config`.

## See also

- [MQ](MQ) for MQTT, a different messaging protocol.
- [Runtime](Runtime) for the queue and callback model.
