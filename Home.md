<div align="center">
  <picture>
    <img width="500" src="logo.png" alt="Selenite">
  </picture>
</div>

---

Selenite is a Lua-agnostic communication library.\
It exposes application-level networking to Lua and keeps the network core in C++.\
The intended surface covers HTTP, WebSocket, raw TCP and UDP, RPC, message queues, WebRTC, binary buffers, and small crypto helpers.

## Quick start

```lua
local selenite = require("selenite")

local server = selenite.http.serve("127.0.0.1", 8080, {
    on_request = function(req, res)
        res:status(200)
        res:send(req.method .. " " .. req.path)
    end,
})

server:get("/health", function(req, res)
    res:send("ok")
end)

while true do
    selenite.runtime()
    selenite.util.sleep(0.01)
end
```

`selenite.http.serve` binds and starts listening before it returns.\
Handler callbacks run only inside `selenite.runtime()`.

The host loads the module with `require("selenite")` or its own loader, opening it also sets a global `selenite` table.\
Artifacts carry per-Lua-version names, see [Getting Started](Getting-Started).

## How the runtime works

Call `selenite.runtime()` periodically on the thread that owns the Lua state, outside a callback.\
Callbacks run only inside `selenite.runtime()`, and no callback touches Lua before the asynchronous method returns.

See [Runtime](Runtime) for the pump, stats, error shape, and handle rules.

## Module status

| Module | Purpose | Status |
| --- | --- | --- |
| `selenite.runtime` | Owner-thread queue and dispatch | Implemented |
| `selenite.raw` | Async TCP client, TCP server, and UDP | Implemented |
| `selenite.http` | Async client, streaming, HTTP/1.1 and HTTP/2 server, routing, middleware, body helpers, compression, sessions | Implemented |
| `selenite.ws` | WebSocket client and server, compression, heartbeat, reconnect | Implemented |
| `selenite.buffer` | Binary buffers | Implemented |
| `selenite.codecs` | JSON, XML, hex, base64 | Implemented |
| `selenite.rpc` | JSON-RPC 2.0 over HTTP | Implemented |
| `selenite.mq` | MQTT 3.1.1 client, QoS 0/1/2, reconnect | Implemented |
| `selenite.nats` | NATS core plus JetStream/KV/object store subsets | Implemented |
| `selenite.redis` | RESP2 and RESP3 client for Redis and Valkey | Implemented |
| `selenite.sql` | Postgres and MySQL/MariaDB wire-protocol clients | Implemented, default on |
| `selenite.sodium` | libsodium wrappers | Implemented, default on |
| `selenite.util` | Clock, sleep, await, UUID, URL, address resolve | Implemented |
| `selenite.rtc` | WebRTC data channels | Implemented, default on |

## Documentation

- [Getting Started](Getting-Started): requirements, CMake presets, TLS, HTTP/2, HTTP/3, zlib, sodium defaults, and testing.
- [Runtime](Runtime): pump, queue, handle lifetime, errors.
- [HTTP](HTTP), [WebSocket](WebSocket), [Raw](Raw): transports.
- [RPC](RPC), [MQ](MQ), [NATS](NATS), [Redis](Redis), [SQL](SQL): application protocols.
- [Sodium](Sodium), [Codecs](Codecs), [Buffer](Buffer), [Util](Util): helpers.
