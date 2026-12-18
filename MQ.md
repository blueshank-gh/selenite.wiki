# MQ (MQTT)

`selenite.mq` is an asynchronous MQTT client.\
MQTT 3.1.1 (`protocol_version = 4`) is the default, and `protocol_version = 5` is accepted with minimal framing.\
It supports QoS 0, 1, and 2, keep-alive, Last Will, user name and password auth, topic wildcards, reconnect, and resubscribe.\
NATS lives in `selenite.nats`, and AMQP and RabbitMQ are unsupported.

## Connect

```text
selenite.mq.connect(url [, options]) -> client, err
```

- `url` uses `mqtt` or `mqtts`, with default ports 1883 and 8883.
- `mqtts` requires TLS support and otherwise returns `nil, "tls_unavailable"`.
- Connecting is asynchronous, `connect` returns the handle immediately, and callers wait for `on_connect` before publishing or subscribing.

### Options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `client_id` | string | generated | MQTT client identifier |
| `clean_session` | boolean | true | Clean session flag |
| `keepalive_s` | integer | 60 | Keep-alive seconds, `keep_alive` is an alias |
| `username` | string | nil | User name |
| `password` | string | nil | Password, requires `username` |
| `will` | table | nil | Last Will `{ topic, payload, qos, retain }` |
| `protocol_version` | integer | 4 | `4` for MQTT 3.1.1, `5` for minimal MQTT 5 framing |
| `max_packet_bytes` | integer | 1048576 | Inbound and outbound packet limit |
| `connect_timeout_ms` | integer | 30000 | TCP connect and `CONNACK` wait |
| `verify_tls` | boolean | true | Verify broker certificate for `mqtts` |
| `server_name` | string | host | SNI and certificate host name |
| `ca_pem` | string | nil | Inline PEM CA bundle for `mqtts`, overrides system trust when verifying |
| `cert_pem` | string | nil | Inline PEM client certificate chain for mutual TLS |
| `key_pem` | string | nil | Inline PEM client private key, required with `cert_pem` |
| `reconnect` | boolean | true | Reconnect after unexpected drop once connected |
| `reconnect_delay_ms` | integer | 250 | Exponential backoff base delay |
| `max_reconnect_attempts` | integer | 0 | Attempt limit, `0` means no limit |
| `reconnect_jitter_ms` | integer | 0 | Random jitter per reconnect delay |
| `on_connect` | function | nil | Called with `(self)` after `CONNACK` succeeds |
| `on_disconnect` | function | nil | Called with `(self, err)` on unexpected drop |
| `on_reconnect` | function | nil | Called with `(self)` after reconnect and resubscribe |
| `on_error` | function | nil | Called with `(self, err)` for async errors |

- `will.qos` accepts 0 or 1, and `will.retain` defaults to false.
- `ca_pem`, `cert_pem`, and `key_pem` require `mqtts`, and `cert_pem` without `key_pem` or a TLS PEM option on plaintext returns `tls_config`.
- Client TLS material uses inline PEM strings, and MQ options do not read files.

### Client methods

```text
client:publish(topic, payload [, options]) -> boolean, err
client:subscribe(topic [, options]) -> subscription, err
client:unsubscribe(topic_or_subscription) -> boolean, err
client:close() -> boolean
client:id() -> integer
client:is_connected() -> boolean
client:status() -> string
```

- `publish`, `subscribe`, and `unsubscribe` return `nil, "not_connected"` until `on_connect` fires.
- `close` is idempotent, and `status()` returns `"connecting"`, `"connected"`, or `"closed"`.
- Reconnect starts after one successful connection, a failed initial connect does not retry, and active subscriptions resend before `on_reconnect`.

## Publish

```lua
client:publish("sensors/room1/temp", "21.5", {
    qos = 1,
    retain = false,
    on_ack = function(self)
        print("acknowledged")
    end,
})
```

### Publish options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `qos` | integer | 0 | 0, 1, or 2 |
| `retain` | boolean | false | Set the retain flag |
| `on_ack` | function | nil | Called with `(self)` when the QoS 1 or QoS 2 flow completes |
| `on_error` | function | nil | Called with `(self, err)` when the publish fails |

- QoS 0 returns `true` when queued, and QoS 1 and 2 return `true` when queued while completion arrives through `on_ack`.
- A packet id allocation failure returns `nil, "queue_full"`.
- `qos` outside 0 to 2 returns `nil, "invalid_argument"`.
- Publish topics reject wildcards with `nil, "invalid_argument"`.

## Subscribe

```lua
local subscription = client:subscribe("sensors/+/temp", {
    qos = 1,
    on_message = function(self, topic, payload, meta)
        print(topic, payload, meta.qos, meta.retain, meta.dup)
    end,
})
```

### Subscribe options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `qos` | integer | 0 | Requested maximum QoS, 0, 1, or 2 |
| `on_message` | function | nil | Called for each matching message |

- Filters follow MQTT rules: `+` occupies a whole level and `#` is only final, and malformed filters return `nil, "invalid_argument"`.
- The callback signature is `(self, topic, payload, meta)`.
- The client matches active subscriptions against `+` and `#` filters and invokes every matching callback, while closed or removed subscriptions stop.

`meta` is a table with:

| Field | Type | Meaning |
| --- | --- | --- |
| `qos` | integer | Delivered QoS |
| `retain` | boolean | Retain flag |
| `dup` | boolean | Duplicate flag |

### Subscription methods

```text
subscription:on_message(fn) -> subscription
subscription:unsubscribe() -> boolean
subscription:id() -> integer
```

- `client:unsubscribe` accepts a subscription handle or filter string.
- A handle removes the local subscription and sends `UNSUB`, while a string finds a matching subscription or sends `UNSUB` for that filter.

## Complete example

```lua
local client = selenite.mq.connect("mqtt://127.0.0.1:1883", {
    client_id = "selenite_example",
    keepalive_s = 30,
    on_connect = function(self)
        self:subscribe("sensors/+/temp", {
            qos = 1,
            on_message = function(sub, topic, payload, meta)
                print(topic, payload, meta.qos)
            end,
        })
        self:publish("sensors/room1/temp", "21.5", { qos = 1 })
    end,
    on_error = function(self, err)
        print(err.code, err.message)
    end,
})

local deadline = selenite.util.now() + 10.0
while selenite.util.now() < deadline do
    selenite.runtime()
    selenite.util.sleep(0.01)
end

client:close()
```

## MQTT 5 limitations

`protocol_version = 5` changes the packet framing only:

- Outbound packets include a zero-length property block where MQTT 5 requires one, and inbound property blocks are parsed and skipped.
- MQTT 5 properties are not exposed to Lua, with no API for user properties, content type, response topic, correlation data, or subscription identifiers.
- MQTT 5 reason codes are not structured beyond the optional `reason_code` on an error table, and shared subscriptions and request/response metadata are not implemented.
- `protocol_version = 5` interoperates with a broker for behavior without properties, but do not depend on property-level features.

## Errors

| Code | Extra | Meaning |
| --- | --- | --- |
| `invalid_argument` | nil | Bad URL or option |
| `not_connected` | nil | Publish or subscribe before connect |
| `connect_error`, `dns_error`, `tls_error`, `tls_unavailable`, `tls_config` | nil | TCP, DNS, or TLS failure |
| `mqtt_refused` | `mqtt_code` 1 to 5 | `CONNACK` refusal |
| `protocol_error` | nil | Malformed or oversized broker frame |
| `connection_closed`, `mqtt_error` | optional `reason_code` | Unexpected disconnect |
| `timeout` | nil | Keep-alive or connect timeout |
| `reconnect_exhausted` | nil | Reconnect attempts exhausted |
| `queue_full` | nil | Packet id or queue exhausted |

`CONNACK` codes 1 to 5 appear as `mqtt_code`:

| `mqtt_code` | Meaning |
| --- | --- |
| 1 | Unacceptable protocol version |
| 2 | Identifier rejected |
| 3 | Server unavailable |
| 4 | Bad user name or password |
| 5 | Not authorized |

## Security and limits

- `max_packet_bytes` defaults to 1 MiB, and a larger declared remaining length fails with `protocol_error` before buffering.
- Publish topics reject wildcards, and subscription filters enforce `+` and `#` placement.
- TLS verification defaults to true using `ca_pem` when provided or the system trust store including Windows ROOT and CA stores otherwise, and `verify_tls = false` disables chain and hostname verification.
- MQTT 3.1.1 remaining length is limited to four bytes and the protocol maximum before the local cap.
- Client certificate, CA bundle, and mutual TLS options work with `mqtts`.

## Threading and lifecycle

- Callbacks run only on the owner thread inside `selenite.runtime()`, never before the next call.
- `publish`, `subscribe`, and `unsubscribe` return before the socket write completes.
- Keep-alive pings and reconnect are automatic.
- `close` stops the client, discards queued inbound events, and releases callbacks on the owner thread.

## See also

- [NATS](NATS) for the other messaging client, which uses different semantics.
- [Raw](Raw) for the underlying Asio transport model.
- [Runtime](Runtime) for callback and close rules.
