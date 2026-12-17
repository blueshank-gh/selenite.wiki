# Runtime

`selenite.runtime` pumps the event queue for the Lua state.

Call it periodically on the thread that owns the Lua state, outside a network callback:

```text
selenite.runtime([options]) -> stats, errors
```

## Options

Optional per-call overrides for that pump call only. The persistent defaults are set through `selenite.runtime.configure`.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `max_events` | integer | 512 | Maximum events drained by this call |
| `max_tasks` | integer | 128 | Maximum ready handler tasks resumed by this call |

## Configuration

```text
selenite.runtime.configure(options) -> stats | nil, code, message
```

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `capacity` | integer | 4096 | Mailbox capacity, 1 to 1048576 |
| `overflow` | string | `"drop"` | Overflow mode, `"drop"` or `"error"` |
| `max_events` | integer | 512 | Default maximum events drained by `selenite.runtime()` |
| `max_tasks` | integer | 128 | Default maximum ready handler tasks resumed by `selenite.runtime()` |
| `io_threads` | string or integer | 1 | I/O worker count, `"auto"` or an integer from 1 to 64 |
| `cpu_threads` | string or integer | `"off"` | CPU pool worker count, `"off"`, `"auto"`, or an integer from 1 to 8 |
| `cpu_force` | boolean | `false` | Allow explicit `cpu_threads` above the CPU budget |

- `io_threads = "auto"` uses 1 worker at budgets of 2 or fewer CPUs.
- Larger budgets use up to 8 I/O workers.
- `cpu_threads = "auto"` disables the pool when `io_workers * 2 >= cpu_budget`.
- Explicit `cpu_threads` values are clamped so `io_workers + cpu_workers + 1 <= cpu_budget`.
  - `cpu_force = true` skips the clamp.
  - `stats.cpu_workers_requested` reports the requested count and `stats.cpu_workers` reports the effective count.
- Compression stays on the shard for small jobs.
  - Fixed response bodies stay local below 8 KiB and decompression stays local below 64 KiB.
  - Streaming chunks below 32 KiB stay local unless the pool has spare capacity and the shard has 256 KiB of pending output.
  - Jobs stay local when I/O workers already provide enough parallelism or the pool queue is full.
- Changing `io_threads` requires no live handles, auxiliary handles, event targets, or tasks.
- Changing `cpu_threads` or resizing an active pool requires an idle pool.
  - These changes return `nil, "busy", message` otherwise.
- The returned table matches `selenite.runtime.stats()`.
- `max_events` and `max_tasks` set the persistent pump defaults.
  - Passing the same fields directly to `selenite.runtime(options)` overrides them for that call only.
  - Omitting the fields keeps the previously configured values.
- Invalid values return `nil, "invalid_argument", message`.

## Stats

```text
selenite.runtime.stats() -> stats
selenite.runtime([options]) -> stats, errors
```

| Field | Type | Meaning |
| --- | --- | --- |
| `drained` | integer | Events dispatched in this `selenite.runtime` call, present only on that return |
| `queued` | integer | Ordinary events still waiting after this call |
| `completions` | integer | Completion events still waiting after this call |
| `capacity` | integer | Effective mailbox capacity |
| `max_events` | integer | Configured default maximum events drained per `selenite.runtime()` call |
| `max_tasks` | integer | Configured default maximum ready handler tasks resumed per `selenite.runtime()` call |
| `handles` | integer | Live handles owned by the runtime, present only on the `selenite.runtime` return |
| `dropped` | integer | Events dropped because the queue was full |
| `overflow` | string | Active overflow mode, `"drop"` or `"error"` |
| `last_error` | string or nil | `"queue_full"` after a full-queue error under `"error"` overflow |
| `io_workers` | integer | Current I/O worker count |
| `cpu_budget` | integer | Detected effective CPU budget |
| `cpu_workers` | integer | Effective CPU pool worker count |
| `cpu_workers_requested` | integer | Requested CPU pool worker count before budget clamping |
| `cpu_force` | boolean | Whether the CPU pool allows oversubscription above the budget clamp |
| `cpu_pool_submissions` | integer | Compression jobs accepted by the CPU pool |
| `cpu_inline_fallbacks` | integer | Compression jobs or chunks kept on the shard while the pool was enabled |
| `cpu_queue_waits` | integer | Pool jobs that queued behind running work |
| `cpu_cancellations` | integer | Pool jobs cancelled before or during execution |
| `cpu_rejected_jobs` | integer | Pool submissions rejected by the queue bound or shutdown |

```lua
while true do
    local stats, errors = selenite.runtime()
    if stats.dropped > 0 then
        print("runtime dropped events:", stats.dropped)
    end
    for _, err in ipairs(errors) do
        print("callback error in " .. err.source .. ": " .. err.message)
    end
    selenite.util.sleep(0.01)
end
```

## Rules

- Callbacks run only on the owner thread inside `selenite.runtime()`.
- No asynchronous method calls a Lua callback before it returns.
- Do not call `selenite.runtime` from inside a runtime callback.
  - It returns `nil, "reentrant"`.
- `selenite.util.await` returns `nil, "reentrant"` when called inside the runtime.
  - Inside an HTTP handler or promise task, use `:await()` on the handle instead.
- HTTP handlers and promise executors run as tasks.
  - A suspended task does not block other tasks or requests.
- Handler and middleware errors become a `500` response while the response is still open and are reported through the runtime error queue.
- Handler timeouts, client disconnects, and server shutdown cancel the handler task.
- Events are bounded.
  - If the owner stops calling `selenite.runtime()`, ordinary events can be dropped and are reported through `stats.dropped` on the next call.

## Handles

- Handles are userdata.
  - Use `handle:method(...)`, not `handle.method(handle, ...)`.
- `close` is idempotent.
  - Closing an already closed handle returns `false` with `closed` where the method reports a code.
- Closed handles receive no new callbacks.
- One-shot operations, HTTP requests, HTTP streams, and RPC calls close themselves after completion.
- The runtime owns cleanup.
  - Garbage collection alone does not guarantee pending work has stopped, so close handles when done.
- Callbacks may close other handles and must not assume other handles are still open.

## Errors

Immediate argument and state failures return `nil` plus a string code.

Asynchronous failures return an error table:

```text
err = {
    code = "string",
    message = "string",
}
```

Some modules add fields such as `module`, `handle`, `mqtt_code`, `data`, and `cause`.

A Lua error raised inside a callback does not unwind into the host.\
It is written to stderr and queued for the next `selenite.runtime()` second return value:

```text
err = {
    source = "callback",
    message = "addon.lua:42: something failed",
}
```

Use `selenite.runtime.on_error(fn)` to receive each error as it is drained instead of looping over the return value.\
Passing `nil` clears the handler.

```text
selenite.runtime.on_error([fn]) -> boolean
```

```lua
selenite.runtime.on_error(function(err)
    print("[selenite] " .. err.source .. ": " .. err.message)
end)

hook.Add("Think", "Selenite.Pump", function()
    selenite.runtime()
end)
```

Both forms describe the same errors, and the queue is cleared by the `runtime()` call that returns them.\
Runtime error sources include `http handler`, `http middleware`, `http session`, `ws handshake`, and `promise`.

Shared codes:

| Code | Meaning |
| --- | --- |
| `invalid_argument` | Bad argument, handle type, or URL |
| `closed` | Handle is closed |
| `timeout` | Operation timed out |
| `queue_full` | A bounded queue is at its limit |
| `not_connected` | An asynchronous client is not connected yet |
| `response_too_large` | A response exceeded the configured cap |
| `tls_unavailable` | A TLS scheme was used without TLS support |
| `tls_error` | TLS handshake or certificate failure |
| `tls_config` | Local TLS configuration or certificate PEM failed |
| `dns_error` | Host resolution failed |
| `connect_error` | Connection failed |
| `connection_closed` | Peer closed the connection |
| `io_error` | Socket read or write failed |
| `bind_error` | Server could not bind the requested address |
| `protocol_error` | Peer violated the protocol |
| `http_error` | HTTP client error with no finer code |
| `ws_error` | WebSocket client error with no finer code |
| `thread_error` | A worker could not be started |
| `reentrant` | Runtime or await called from inside a callback |
| `internal` | Unexpected internal failure |
| `redirect_error` | Invalid or unsupported redirect target |
| `redirect_downgrade` | Refused https to http redirect |
| `redirect_cross_host` | Refused cross-host redirect for a non-safe method |
| `too_many_redirects` | Redirect hop limit reached |
| `socket_error`, `send_error`, `address_error`, `accept_error` | Raw socket failure codes |

Module-specific codes include `crypto_error` and `unsupported` for sodium, `mqtt_refused`, `mqtt_error`, and `reconnect_exhausted` for MQTT, `not_found`, `invalid_response`, `api_error`, and `no_reply` for NATS, and `rpc_error` for RPC transport failures.\
JSON-RPC errors use the numeric JSON-RPC code in `err.code`, see [RPC](RPC).

## See also

- [Util](Util) for `selenite.util.await`, which pumps the runtime while a coroutine waits.
