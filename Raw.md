# Raw TCP and UDP

`selenite.raw` provides asynchronous TCP and UDP sockets.\
Callbacks run on the owner thread inside `selenite.runtime()`.

## Functions

```text
selenite.raw.tcp_connect(host, port [, handlers] [, options]) -> socket
selenite.raw.tcp_listen(host, port [, handlers] [, options]) -> listener
selenite.raw.udp_bind(host, port [, handlers] [, options]) -> socket
```

- `handlers` is a table of callbacks.
- Each callback can also be registered later with the matching method on the handle.
- Passing `nil` or `false` to a callback method replaces the callback with none.
- Callbacks run only inside `selenite.runtime()`.
- Calls to `tcp_listen` or `udp_bind` on the same fixed host and port in the same runtime return the existing handle userdata.
  - `port = 0` creates a distinct handle on each call.
  - Closing the handle, garbage collection, or a failed bind releases the endpoint for reuse.

| Callback | Receives | Applies to |
| --- | --- | --- |
| `on_connect` | `(self)` | TCP client |
| `on_accept` | `(self, socket)` | TCP listener |
| `on_data` | `(self, chunk)` for TCP, `(self, data, peer)` for UDP | sockets |
| `on_close` | `(self)` | sockets and listeners |
| `on_error` | `(self, err)` | sockets and listeners |

## Socket options

The same option table is accepted by TCP clients, TCP listeners, and UDP sockets.\
Options that do not apply to a transport are ignored.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `nodelay` | boolean | false | Set `TCP_NODELAY` |
| `keepalive` | boolean | false | Enable TCP keep-alive |
| `recv_buffer` | integer | omitted | Positive socket receive buffer in bytes, when omitted the system default is used |
| `send_buffer` | integer | omitted | Positive socket send buffer in bytes, when omitted the system default is used |
| `backlog` | integer | omitted | Positive listener backlog, when omitted the system maximum is used |
| `connect_timeout_ms` | integer | 0 | TCP connect timeout, `0` means no timeout |
| `read_timeout_ms` | integer | 0 | Idle read timeout, `0` means no timeout |
| `write_timeout_ms` | integer | 0 | Write timeout, `0` means no timeout |

When a timeout expires, the handle reports `timeout` and closes.

## TCP client

```lua
local client = selenite.raw.tcp_connect("127.0.0.1", 9000, {
    on_connect = function(self)
        self:send("hello")
    end,
    on_data = function(self, chunk)
        print(chunk)
    end,
    on_error = function(self, err)
        print(err.code, err.message)
    end,
}, {
    nodelay = true,
    connect_timeout_ms = 5000,
})
```

### TCP client TLS options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `tls` | boolean | false | Use TLS for this connection |
| `server_name` | string | host | SNI and certificate host name |
| `verify_tls` | boolean | true | Verify the peer certificate |
| `ca_pem` | string | nil | Inline PEM CA bundle, overrides system trust when verifying |
| `cert_pem` | string | nil | Inline PEM client certificate chain for mutual TLS |
| `key_pem` | string | nil | Inline PEM client private key, required with `cert_pem` |
| `alpn_protocols` | table | nil | Ordered ALPN protocol names to offer |

- `options.tls = true` requires a build with TLS.
- Without it, `tcp_connect` returns `nil, "tls_unavailable"`.
- `ca_pem`, `cert_pem`, `key_pem`, and `alpn_protocols` require `tls = true`, and a certificate without a key or a key without a certificate returns `nil, "tls_config"`.
- Each ALPN protocol name must be nonempty and at most 255 bytes.
- When `verify_tls = true` without `ca_pem`, verification uses the system trust store including the Windows ROOT and CA stores.

### TCP client methods

```text
socket:on_connect(fn) -> socket
socket:on_data(fn) -> socket
socket:on_close(fn) -> socket
socket:on_error(fn) -> socket
socket:send(data) -> boolean, code
socket:close() -> boolean
socket:id() -> integer
```

- `send` queues the write and returns `true`, or `nil, code` when the handle is closed or not a TCP socket.
  - Asynchronous failures arrive through `on_error`.
- `close` is idempotent and returns `false` on an already closed handle.
- A closed handle never receives further callbacks.
- `id()` returns the runtime-unique handle identifier.

## TCP listener

```lua
local listener = selenite.raw.tcp_listen("127.0.0.1", 9000, {
    on_accept = function(self, socket)
        socket:on_data(function(conn, chunk)
            conn:send(chunk)
        end)
    end,
    on_error = function(self, err)
        print(err.code, err.message)
    end,
})
```

### TCP listener TLS options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `tls` | boolean | false | Accept TLS connections |
| `cert_pem` | string | nil | Inline PEM certificate chain, required with `tls` |
| `key_pem` | string | nil | Inline PEM private key, required with `tls` |

- A TLS listener without `cert_pem` or `key_pem` returns `nil, "tls_config"`.
- A TLS listener without TLS support returns `nil, "tls_unavailable"`.
- Accepted sockets inherit the listener's TLS mode and socket options.
- Use `on_accept` to attach `on_data`, `on_close`, and `on_error` to each child socket.

### TCP listener methods

```text
listener:on_accept(fn) -> listener
listener:on_close(fn) -> listener
listener:on_error(fn) -> listener
listener:connections() -> table
listener:close() -> boolean
listener:id() -> integer
```

- `connections()` returns a new array of active accepted TCP sockets in accept order, and closed sockets are omitted.
- Calling `connections()` on a handle that is not a TCP listener returns `nil, "not_listener"`.

## UDP

```lua
local socket = selenite.raw.udp_bind("127.0.0.1", 9001, {
    on_data = function(self, data, peer)
        self:send_to(data, peer.host, peer.port)
    end,
})
```

### UDP methods

```text
socket:on_data(fn) -> socket
socket:on_close(fn) -> socket
socket:on_error(fn) -> socket
socket:send_to(data, host, port) -> boolean, code
socket:close() -> boolean
socket:id() -> integer
```

- `send_to` queues the datagram and returns `true`, or `nil, code` when the handle is closed or not a UDP socket.
- Asynchronous failures arrive through `on_error`.
- UDP stays plaintext, there is no UDP TLS option.

## Complete TCP echo

```lua
local PAYLOAD = "hello selenite"

local server = selenite.raw.tcp_listen("127.0.0.1", 9000, {
    on_accept = function(self, socket)
        socket:on_data(function(conn, chunk)
            conn:send(chunk)
        end)
    end,
})

selenite.util.sleep(0.05)

local echoed = nil
local client = selenite.raw.tcp_connect("127.0.0.1", 9000, {
    on_connect = function(self)
        self:send(PAYLOAD)
    end,
    on_data = function(self, chunk)
        echoed = chunk
    end,
})

local deadline = selenite.util.now() + 5.0
while echoed == nil and selenite.util.now() < deadline do
    selenite.runtime()
    selenite.util.sleep(0.005)
end

assert(echoed == PAYLOAD)
client:close()
server:close()
```

## Security defaults

- `tcp_listen` and `udp_bind` with an empty host bind `127.0.0.1`.
  - Pass an explicit non-loopback host such as `0.0.0.0` to accept remote peers.
- TLS verification defaults to true for `tls = true`.
- UDP has no encryption or authentication.

## Limits

- TCP and UDP payloads are copied through Lua strings, there is no explicit per-message size cap in the binding.
- Read and write timeouts are opt-in.
  - A slow peer can hold a connection open until a configured timeout or close.

## See also

- [Runtime](Runtime) for the queue and callback rules.
- [WebSocket](WebSocket) and [HTTP](HTTP) for the higher-level transports built on the same runtime.
