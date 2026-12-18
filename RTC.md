# RTC (WebRTC data channels)

`selenite.rtc` exposes WebRTC data channels through libdatachannel.\
Media tracks and WebSocket are out of scope, and signaling is not provided.\
Transport local descriptions and ICE candidates yourself over HTTP, WebSocket, a socket, or another channel, and a signaling transport can use `selenite.http` routes and `selenite.ws` upgrade routes.

## Peer connection

```text
selenite.rtc.peer([options]) -> pc, err
```

`peer` creates a handle immediately and keeps it open until `pc:close()` or garbage collection.

### Options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `ice_servers` | table | empty | ICE server URL array, for example `{ "stun:stun.example.org" }` |
| `bind_address` | string | any | Local ICE agent address |
| `certificate_type` | string | `"default"` | `"default"`, `"ecdsa"`, or `"rsa"` |
| `enable_ice_tcp` | boolean | false | Allow ICE TCP candidates |
| `enable_ice_udp_mux` | boolean | false | Use ICE UDP mux |
| `disable_auto_negotiation` | boolean | false | Disable automatic offer and answer generation |
| `transport_policy` | string | `"all"` | `"all"` or `"relay"` |
| `port_range_begin` | integer | 0 | First local ICE port, `0` means automatic |
| `port_range_end` | integer | 0 | Last local ICE port, `0` means automatic |
| `mtu` | integer | 0 | SCTP MTU, `0` means automatic |
| `max_message_size` | integer | 0 | Maximum SCTP message size, `0` means library default |
| `disable_fingerprint_verification` | boolean | false | Skip DTLS fingerprint check, requires libdatachannel 0.25 or newer |
| `on_local_description` | function | nil | Called with `(pc, sdp, type)` |
| `on_local_candidate` | function | nil | Called with `(pc, candidate, mid)` |
| `on_state` | function | nil | Called with `(pc, state)` |
| `on_ice_state` | function | nil | Called with `(pc, state)` |
| `on_gathering_state` | function | nil | Called with `(pc, state)` |
| `on_data_channel` | function | nil | Called with `(pc, dc)` for a remote data channel |

`port_range_begin` and `port_range_end` must be between 0 and 65535, and when both are set the begin port must not exceed the end port.\
Invalid option values return `nil, "invalid_argument"`.

### State strings

`on_state`, `on_ice_state`, and `on_gathering_state` report `"new"`, `"connecting"`, `"connected"` for peer and ICE connected, ICE completed, and gathering complete, `"disconnected"`, `"failed"`, or `"closed"`.

### Peer methods

```text
pc:create_data_channel(label [, options]) -> dc, err
pc:set_local_description([type]) -> true, err
pc:set_remote_description(sdp, type) -> true, err
pc:add_remote_candidate(candidate [, mid]) -> true, err
pc:local_description([type]) -> sdp, err
pc:remote_description([type]) -> sdp, err
pc:close() -> boolean
pc:is_closed() -> boolean
pc:state() -> string
pc:on_state(fn) -> pc
pc:on_ice_state(fn) -> pc
pc:on_gathering_state(fn) -> pc
pc:on_local_description(fn) -> pc
pc:on_local_candidate(fn) -> pc
pc:on_data_channel(fn) -> pc
```

- `set_local_description` accepts `nil`, `"offer"`, `"answer"`, `"pranswer"`, or `"rollback"`, and `set_remote_description` requires the SDP string and type.
- `local_description` and `remote_description` return current SDP, and an optional type must match or the call returns `nil, "rtc_error"`.
- `close` is idempotent, closes data channels, and `state()` returns `"closed"` once close is requested.
- Calls on a closed handle return `nil, "closed"`, except `close`, `is_closed`, and `state`.
- Passing `nil` or `false` to a peer `on_*` method clears that callback.

## Data channels

```text
dc:send(data) -> true, err
dc:close() -> boolean
dc:is_open() -> boolean
dc:is_closed() -> boolean
dc:label() -> string
dc:protocol() -> string
dc:stream() -> integer
dc:buffered_amount() -> integer
dc:max_message_size() -> integer
dc:on_open(fn) -> dc
dc:on_message(fn) -> dc
dc:on_close(fn) -> dc
dc:on_error(fn) -> dc
```

- `send` accepts a Lua string and sends a binary SCTP message, with binary-safe Lua strings.
- A payload larger than `INT_MAX` bytes returns `nil, "invalid_argument"`.
- `on_message` is called with `(dc, message)`.
- Passing `nil` or `false` to a channel `on_*` method clears that callback.

### Data channel options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `unordered` | boolean | false | Allow unordered delivery |
| `unreliable` | boolean | false | Use unreliable mode |
| `max_packet_life_time` | integer | 0 | Packet lifetime in milliseconds |
| `max_retransmits` | integer | 0 | Retransmission limit |
| `protocol` | string | empty | Channel protocol name |
| `negotiated` | boolean | false | Use a pre-negotiated channel |
| `manual_stream` | boolean | false | Use the supplied stream id |
| `stream` | integer | 0 | Stream id 0 to 65534 when `manual_stream` is true |

`unreliable` enables when the option is true or `max_packet_life_time` or `max_retransmits` is positive.

## Signaling example

```lua
local left = selenite.rtc.peer({ disable_auto_negotiation = true })
local right = selenite.rtc.peer({ disable_auto_negotiation = true })

right:on_data_channel(function(pc, dc)
    dc:on_message(function(self, message)
        print("received", message)
    end)
end)

left:on_local_description(function(pc, sdp, kind)
    right:set_remote_description(sdp, kind)
    if kind == "offer" then
        right:set_local_description("answer")
    end
end)

right:on_local_description(function(pc, sdp, kind)
    left:set_remote_description(sdp, kind)
end)

left:on_local_candidate(function(pc, candidate, mid)
    right:add_remote_candidate(candidate, mid)
end)

right:on_local_candidate(function(pc, candidate, mid)
    left:add_remote_candidate(candidate, mid)
end)

local dc = left:create_data_channel("example")
left:set_local_description("offer")
```

Forward descriptions and candidates over your own signaling transport, and buffer candidates that arrive before the remote description.

## Build

| Option | Default | Meaning |
| --- | --- | --- |
| `SELENITE_ENABLE_RTC` | ON | Enable the module and locate libdatachannel |
| `SELENITE_REQUIRE_RTC` | OFF | Fail configuration instead of disabling the module when libdatachannel is missing |
| `SELENITE_RTC_ROOT` | empty | Prefix of a libdatachannel installation |

Without libdatachannel, `SELENITE_REQUIRE_RTC=OFF` continues with a warning and `selenite.rtc` returns `rtc_unavailable`, while `ON` fails configuration.\
libdatachannel must be built without media and WebSocket support to keep that code out of the link, and the data channel API is independent of those features.

## Errors

Errors use the shared error table with `code` and `message`.

| Code | Meaning |
| --- | --- |
| `invalid_argument` | Bad option, label, or description type |
| `closed` | Method on a closed peer or channel |
| `rtc_error` | libdatachannel call failure or unavailable description |
| `unsupported` | Fingerprint toggle on older libdatachannel |
| `rtc_unavailable` | Build without the module |

## Security and limits

- `disable_fingerprint_verification = true` disables DTLS fingerprint checks and removes channel authentication.
  - It requires libdatachannel 0.25 or newer, older builds return `nil, "unsupported"`, and controlled testing is the only safe use.
- Signaling authenticity is your responsibility, and an attacker replacing SDP or candidates can redirect or impersonate a peer.
- `transport_policy = "relay"` requires a TURN server in `ice_servers`.
- Message size and stream id limits follow the linked libdatachannel and SCTP stack.

## Threading and lifecycle

- Callbacks run only on the owner thread inside `selenite.runtime()`, and callbacks after close are dropped.
- Closing a handle marks it closed and releases resources, and peers own their data channels and close them on close or garbage collection.

## See also

- [Runtime](Runtime) for callback and close rules.
- [WebSocket](WebSocket) for a different message transport.
- [Raw TCP and UDP](Raw) for a signaling transport you can build on.
