# Runtime

`selenite.runtime` schedules events and tasks and delivers callback errors for the Lua state.

Call the pump on the thread that owns the Lua state, outside a network callback:

```text
selenite.runtime.poll([options]) -> stats
selenite.runtime.errors() -> errors
selenite.runtime([options]) -> stats, errors
selenite.runtime.wait([timeout]) -> boolean
```

## Pump model

- `poll()` owns scheduling and `errors()` owns error delivery.
- `runtime([options])` is the compatibility combined pump and runs poll followed by errors.
- Use `runtime()` for simple loops, or call `poll()` and `errors()` separately when a host controls error reporting independently.
- `on_error` receives errors only when `runtime()` or `errors()` drains them, not when `poll()` runs.
- `wait()` wakes for scheduling work or queued errors, so a split host loop calls both halves after it returns true.

```lua
while selenite.runtime.wait(1.0) do
    selenite.runtime.poll()
    selenite.runtime.errors()
end
```

## poll

`selenite.runtime.poll` drains events and resumes ready tasks without consuming errors or invoking `on_error`.

- Accepts the same per-call options as `selenite.runtime()`.
- Returns a stats table with `drained` and `handles`.
- Leaves callback errors queued for `errors()` or `runtime()`.
- Returns `nil, "reentrant"` inside a callback.

## errors

`selenite.runtime.errors` drains the error queue and returns a 1-based array of callback errors without draining events or resuming tasks.

- Passes each drained error to `on_error` when the handler is installed.
- Still returns the full drained batch to the caller.
- Queues errors thrown by the handler with source `on_error` for the next drain.
- Returns `nil, "reentrant"` inside a callback.

## wait

`selenite.runtime.wait` blocks the owner thread until scheduling work or a queued error is pending, the timeout expires, or shutdown begins.

- Does not dispatch callbacks or drain work, so call `poll()`, `errors()`, or `runtime()` after it returns true.
- Takes an optional timeout in seconds that must be non-negative.
- Returns false on timeout or shutdown.
- Returns `nil, "invalid_argument"` for a bad timeout.
- Returns `nil, "reentrant"` inside a callback.

```lua
while selenite.runtime.wait(1.0) do
    selenite.runtime()
end
```

A split host loop can drain scheduling and errors independently:

```lua
while selenite.runtime.wait(1.0) do
    selenite.runtime.poll()
    selenite.runtime.errors()
end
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
| `max_events` | integer | 512 | Default maximum events drained by `runtime()` or `poll()` |
| `max_tasks` | integer | 128 | Default maximum ready handler tasks resumed by `runtime()` or `poll()` |
| `max_errors` | integer | 256 | Maximum queued callback errors, 1 to 65536 |
| `max_error_bytes` | integer | 1048576 | Maximum queued error source and message bytes, 1 to 67108864 |
| `io_threads` | string or integer | 1 | I/O worker count, `"auto"` or an integer from 0 to 64 |
| `cpu_threads` | string or integer | `"off"` | CPU pool worker count, `"off"`, `"auto"`, or an integer from 1 to 8 |
| `cpu_force` | boolean | `false` | Allow explicit `cpu_threads` above the CPU budget |

- `io_threads = 0` runs all I/O inline on the owner thread with no I/O worker threads.
- `io_threads = "auto"` uses inline mode at budgets of 1 or fewer CPUs and 1 worker at a budget of 2 CPUs.
- Larger budgets use up to 8 I/O workers.
- Inline I/O runs during `runtime()` polls and blocking `runtime.wait()` calls.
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
  - Passing the same fields directly to `runtime(options)` or `poll(options)` overrides them for that call only.
  - Omitting the fields keeps the previously configured values.
- Invalid values return `nil, "invalid_argument", message`.

## Stats

```text
selenite.runtime.stats() -> stats
selenite.runtime.poll([options]) -> stats
selenite.runtime([options]) -> stats, errors
```

| Field | Type | Meaning |
| --- | --- | --- |
| `drained` | integer | Events dispatched in this `runtime()` or `poll()` call, present only on pump returns |
| `queued` | integer | Ordinary events still waiting after this call |
| `completions` | integer | Completion events still waiting after this call |
| `capacity` | integer | Effective mailbox capacity |
| `max_events` | integer | Configured default maximum events drained per `selenite.runtime()` call |
| `max_tasks` | integer | Configured default maximum ready handler tasks resumed per `selenite.runtime()` call |
| `errors_pending` | integer | Callback errors waiting in the runtime error queue |
| `errors_dropped` | integer | Callback errors dropped because the error queue was full |
| `errors_total` | integer | Total callback errors reported to the runtime, including dropped errors |
| `handles` | integer | Live handles owned by the runtime, present only on `runtime()` and `poll()` returns |
| `dropped` | integer | Events dropped because the queue was full |
| `overflow` | string | Active overflow mode, `"drop"` or `"error"` |
| `last_error` | string or nil | `"queue_full"` after a full-queue error under `"error"` overflow |
| `io_workers` | integer | Current I/O worker count, `0` for inline I/O |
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

- Callbacks run only on the owner thread inside `runtime()`, `poll()`, `errors()`, or an await pump.
- No asynchronous method calls a Lua callback before it returns.
- Do not call `selenite.runtime`, `selenite.runtime.poll`, or `selenite.runtime.errors` from inside a runtime callback.
  - Each returns `nil, "reentrant"`.
- `poll()` leaves callback errors queued, so call `errors()` or `runtime()` to deliver them.
- `selenite.util.await` returns `nil, "reentrant"` when called inside the runtime.
  - Inside an HTTP handler or promise task, use `:await()` on the handle instead.
- HTTP handlers and promise executors run as tasks.
  - A suspended task does not block other tasks or requests.
- Handler and middleware errors become a `500` response while the response is still open and are reported through the runtime error queue.
- Handler timeouts, client disconnects, and server shutdown cancel the handler task.
- Events are bounded.
  - If the owner stops calling `runtime()` or `poll()`, ordinary events can be dropped and are reported through `stats.dropped` on the next pump call.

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

Some modules add fields such as `module`, `handle`, `mqtt_code`, `redis_code`, `data`, and `cause`.

A Lua error raised inside a callback does not unwind into the host.

- The error is written to stderr when accepted by the error queue.
- It is queued for the next `runtime()` second return value or `errors()` result.

```text
err = {
    source = "callback",
    message = "addon.lua:42: something failed",
}
```

Use `selenite.runtime.on_error(fn)` to receive each error as `runtime()`, `errors()`, or an await pump drains it instead of looping over the return value.

- `poll()` never invokes the handler because it does not drain errors.
- Passing `nil` or `false` clears the handler.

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

### Callback error queue

- `runtime()` and `errors()` drain the same queue, and each call clears the batch it drains.
- When `on_error` is installed, the handler receives each drained error while the caller still receives the same batch.
- Callback error sources include `http handler`, `http middleware`, `http session`, `ws handshake`, `on_error`, and `promise`.
- The queue keeps the oldest entries and drops the newest when `max_errors` or `max_error_bytes` is reached.
- Messages truncate at 16384 bytes before queuing, and `stderr` logging stops for dropped entries.
- Errors thrown by `on_error` are reported with source `on_error` and do not stop the remaining batch.
- Clearing or replacing `on_error` mid-batch stops handler delivery, preserves the returned `runtime()` batch, and requeues remaining errors for await pumps.
- Runtime shutdown clears pending errors.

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
