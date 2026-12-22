# Performance

Smoke benchmark results for `v0.7.4-pre` on Windows 11 x86-64 Release, recorded on `12/22/2026`.\
**Keep in mind these benchmarks are done by myself, which is already huge bias especially with my system setup.**\
I highly recommend anyone coming across this to not consider these as evidence.\
Instead I would look for independent benchmarks from others or doing this yourself.\
I use these benchmarks to check for issues pertaining to selenite itself, not as a leaderboard.

Community deserves to perform their own benchmarks and evaluate based on their own use-cases, rather than a single person who is the maintainer doing it.\
If you have evidence, want to contribute to changing the benchmarks or make an official statement on them, feel free to let me know in the github issues.

## Method

- Host is Intel Core i9-12900K, 16 cores and 24 threads, 32 GiB RAM, Windows 11 Pro 10.0.26100.
- Build is the default Release preset with TLS, HTTP/2, zlib, Brotli, zstd, sodium, and WebRTC.
- Heavy desktop applications were closed before the runs.
- Core rows use `selenite_bench --full` with one runtime worker, `cpu_pool=off`, loopback networking, and one fresh process per scenario.
- Rows report the median of three runs, with `[min-max]` ranges for throughput.
- Process CPU covers every thread including the load generator, while worker CPU covers runtime I/O and CPU pool threads only.
- RSS is current working set at scenario end, reported as the median of three fresh processes per scenario.
- Broker rows use a Lua protocol mock over loopback, not real NATS, Redis, or MQTT servers.
- Service rows use a separate Selenite process over loopback.
  - RTC peers share one Lua runtime.
- HTTP/1 rows in `tools/bench` use plaintext loopback with an in-process C++ handler.
  - HTTP/2 rows in `tools/bench` use TLS.
- HTTP/1 and HTTP/2 clients validate status 200 and the `ok` body.

## Core

| Scenario | Throughput median [range] | p50 | p99 | Process CPU us/op | Worker CPU us/op | Allocs/op | Config |
|---|---:|---:|---:|---:|---:|---:|---|
| Raw TCP small | 342,227 msg/s [336,862-345,633] | 45 us | 79 us | 3.12 | 3.12 | 2.00 | 64 B, window 16 |
| Raw TCP 64 KiB | 14,353 msg/s [14,291-14,541] | 279 us | 478 us | 70.31 | 70.31 | 2.67 | window 4 |
| HTTP/1 low | 94,394 req/s [93,965-94,936] | 41 us | 87 us | 20.31 | 10.16 | 4.00 | 4 connections |
| HTTP/1 medium | 96,349 req/s [95,542-97,027] | 321 us | 628 us | 19.53 | 9.38 | 4.00 | 32 connections |
| HTTP/1 large response | 9,475 req/s [7,077-9,743] | 103 us | 187 us | 125.00 | 85.94 | 5.01 | 128 KiB, 1 in flight |
| HTTP/1 gzip response | 390 req/s [388-390] | 40.9 ms | 42.5 ms | 2,539.06 | 2,523.44 | 16.06 | 128 KiB, 16 concurrent |
| HTTP/1 large request | 5,452 req/s [5,326-5,732] | 214 us | 431 us | 218.75 | 164.06 | 12.01 | 256 KiB, 1 in flight |
| HTTP/1 gzip request | 1,513 req/s [1,501-1,516] | 10.5 ms | 11.4 ms | 695.31 | 648.44 | 13.02 | 256 KiB decoded, 16 concurrent |
| HTTP/2 TLS | 182,748 req/s [181,508-183,298] | 73 us | 172 us | 6.25 | 3.12 | 19.00 | 1 connection, 16 streams |
| HTTP/2 gzip response | 378 req/s [377-380] | 42.2 ms | 54.2 ms | 2,671.88 | 2,593.75 | 49.03 | 128 KiB, 16 streams |
| HTTP/2 gzip request | 1,048 req/s [1,030-1,049] | 15.1 ms | 19.4 ms | 1,015.62 | 953.12 | 50.27 | 256 KiB decoded, 16 streams |
| WebSocket echo | 414,496 msg/s [402,677-425,186] | 37 us | 59 us | 4.69 | 2.34 | 3.73 | 64 B, window 16 |
| HTTP stream | 529.4 streams/s [522.4-531.2], 2.07 GiB/s | 29.0 ms | 29.5 ms | 3,906.25 | 976.56 | 128.50 | 16 streams x 4 MiB |
| HTTP stream gzip | 14.9 streams/s [14.9-14.9], 59.6 MiB/s | 1.06 s | 1.07 s | 71,289.06 | 1,953.12 | 353.75 | 64 MiB incompressible, 16 streams |
| Callback queue 1 producer | 12.38M callbacks/s [11.61M-12.66M] | 15 us | 462 us | 0.16 | 0.00 | 0.01 | 1 producer |
| Callback queue 4 producers | 8.23M callbacks/s [7.18M-8.39M] | 18 us | 319 us | 0.59 | 0.00 | 0.01 | 4 producers |
| Shutdown | 3,522 shutdowns/s [3,439-3,600] | 280 us | 379 us | 390.62 | n/a | 16.00 | 8 connections, 2,500 callbacks |

- HTTP/1 4 to 32 connections is saturation, not scaling.
  - Throughput stays flat while p50 scales about 8 times, matching Little's law.
- HTTP/1 uses one TCP connection per in-flight request while HTTP/2 multiplexes 16 streams on one TLS connection.
  - HTTP/1 is plaintext and HTTP/2 uses TLS, so cross-row rates are not directly comparable.
- HTTP stream rows send 16 streams of 4 MiB each, 64 MiB total, from one writer thread.
  - Latency is stream completion from request start, not per chunk.
  - Gzip stream payload is incompressible.
- Windows thread CPU accounting is quantized to the 15.6 ms tick, so the HTTP stream worker CPU median can be inaccurate at small sample counts.
- Gzip response p50 is about 16 times the 2.5 ms per-request CPU because compression runs inline on one worker when `cpu_pool=off`.
- Four callback producers are slower than one because they contend on the runtime callback queue mutex.
- Shutdown worker CPU is not reported because runtime threads join before the end mark.

## HTTPS hello comparison

`bench/https-hello` serves TLS 1.3 over HTTP/1.1 with 50 keep-alive connections, a LuaJIT handler, and bombardier 2.0.2 over loopback on the same host.
Each entry receives a 3 s warmup and five 5 s measured runs, and the table reports medians.
Selenite serves with `http2 = false` and OpenSSL 3.5.10.\
Rust rows use Rust 1.100.1 with hyper 1.13.1, rustls, and Tokio, the sharded row uses eight single-thread worker runtimes with round-robin connection assignment.\
Rust and Selenite rows pin the server process to P-cores on the hybrid host so Windows does not migrate hidden benchmark processes to E-cores.

| Group | Benchmark | req/s (median) | req/s [min-max] | Mean latency | p99 | Server cores | Peak working set |
|---|---|---:|---:|---:|---:|---:|---:|
| Hono | Bun 1.5.0 + Hono 5.0.4 | 82,283 | 81,772-82,920 | 0.61 ms | 1.14 ms | 1.01 | 42.6 MiB |
| Hono | Deno 2.9.8 + Hono 5.0.4 | 81,584 | 80,539-82,008 | 0.61 ms | 1.10 ms | 1.00 | 100.2 MiB |
| Hono | Node 26.15.0 + Hono 5.0.4 | 60,253 | 59,418-60,752 | 0.83 ms | 1.24 ms | 1.00 | 120.3 MiB |
| Express | Bun 1.5.0 + Express 5.3.0 | 64,769 | 63,508-66,007 | 0.77 ms | 1.89 ms | 1.03 | 98.2 MiB |
| Express | Deno 2.9.8 + Express 5.3.0 | 25,504 | 24,734-25,775 | 1.96 ms | 3.66 ms | 1.05 | 141.2 MiB |
| Express | Node 26.15.0 + Express 5.3.0 | 42,734 | 42,361-43,227 | 1.17 ms | 1.99 ms | 1.00 | 119.9 MiB |
| Native | Bun 1.5.0 (Bun.serve) | 83,379 | 82,902-84,134 | 0.60 ms | 1.09 ms | 1.01 | 32.8 MiB |
| Native | Deno 2.9.8 (Deno.serve) | 82,572 | 81,243-84,255 | 0.61 ms | 1.08 ms | 0.99 | 98.1 MiB |
| Native | Node 26.15.0 (node:https) | 64,027 | 63,275-65,044 | 0.78 ms | 1.20 ms | 1.00 | 111.5 MiB |
| Go | Go 1.27.5 net/http | 201,757 | 198,161-204,487 | 0.25 ms | 1.52 ms | 10.43 | 29.9 MiB |
| Go | Go 1.27.5 fasthttp 1.84.0 | 289,511 | 278,290-291,124 | 0.17 ms | 1.26 ms | 10.76 | 22.1 MiB |
| Rust | Rust 1.100.1 hyper 1.13.1 + rustls | 193,730 | 192,520-200,552 | 0.26 ms | 1.00 ms | 6.01 | 10.9 MiB |
| Rust | Rust 1.100.1 hyper 1.13.1 + rustls with 8 I/O shards | 297,620 | 295,360-303,235 | 0.17 ms | 1.50 ms | 7.92 | 9.0 MiB |
| Selenite | Selenite 0.7.4-pre LuaJIT 1 I/O worker | 73,408 | 73,167-74,273 | 0.68 ms | 1.15 ms | 1.27 | 17.9 MiB |
| Selenite | Selenite 0.7.4-pre LuaJIT 4 I/O workers | 198,545 | 196,763-203,475 | 0.25 ms | 1.51 ms | 4.74 | 18.5 MiB |
| Selenite | Selenite 0.7.4-pre LuaJIT 6 I/O workers | 246,765 | 246,213-248,386 | 0.20 ms | 1.50 ms | 6.81 | 18.9 MiB |
| Selenite | Selenite 0.7.4-pre LuaJIT 8 I/O workers | 254,737 | 253,781-266,431 | 0.20 ms | 1.50 ms | 7.63 | 19.3 MiB |

- Selenite 1w reaches 73,408 req/s at 1.27 cores, and 4w reaches 198,545 req/s at 4.74 cores.
  - The 1w rate is below the previous run because request-table and response framing work now runs on the saturated I/O shard.
- Selenite 6w reaches 246,765 req/s at 6.81 cores, and 8w reaches 254,737 req/s at 7.63 cores.
- Rust hyper shards reaches 297,620 req/s at 7.92 cores, while multi-threaded Rust hyper reaches 193,730 req/s at 6.01 cores.
- Single-threaded Bun and Deno native rows reach 83,379 and 82,572 req/s at about one core, while Node reaches 64,027 req/s.
- Go and Rust rows use multiple cores, so compare them with Selenite by throughput and server cores together.
  - At 8 workers, Rust hyper shards is about 17% faster than Selenite 8w while using 7.92 versus 7.63 server cores.
- This harness differs from the Core HTTP/1 rows, which use plaintext loopback with an in-process C++ handler.
  - Rates from the two harnesses are not directly comparable.

## Gzip with `cpu_pool=auto`

`cpu_pool=auto` uses 4 workers on this host.

| Scenario | `cpu_pool=off` | off p50 | `cpu_pool=auto` [range] | auto p50 | auto Worker CPU us/op |
|---|---:|---:|---:|---:|---:|
| HTTP/1 gzip response 128 KiB | 390 req/s | 40.9 ms | 1,575 req/s [1,575-1,576] | 10.1 ms | 2,570.31 |
| HTTP/1 gzip request 256 KiB decoded | 1,513 req/s | 10.5 ms | 7,254 req/s [7,181-7,326] | 2.14 ms | 578.12 |
| HTTP/2 gzip response 128 KiB | 378 req/s | 42.2 ms | 1,524 req/s [1,512-1,536] | 10.1 ms | 2,750.00 |
| HTTP/2 gzip request 256 KiB decoded | 1,048 req/s | 15.1 ms | 2,248 req/s [2,214-2,466] | 5.58 ms | 906.25 |
| HTTP stream gzip 64 MiB | 14.9 streams/s | 1.06 s | 59.3 streams/s [58.9-59.6], 237 MiB/s | 266.7 ms | 71,289.06 |

## Memory

- Raw TCP, WebSocket, shutdown, and non-gzip HTTP/1 rows range from 7.5 MB to 8.9 MB.
- HTTP/2 and gzip rows range from 9.6 MB to 15.7 MB.
- Stream rows are 9.5 MB to 9.9 MB, and callback queue rows are 13.3 MB.

## Broker clients (mock)

These rows use a loopback Lua mock broker, not real broker servers.\
Rows marked `batch` report batch completion latency.

| Scenario | Throughput median [range] | p50 | p99 | Config |
|---|---:|---:|---:|---|
| NATS publish 64 B | 684,339 msg/s [662,424-756,517] | 346 us | 711 us | batch 256 |
| NATS publish 4 KiB | 111,215 msg/s [94,583-115,361] | 557 us | 820 us | batch 64 |
| NATS publish 64 KiB | 13,214 msg/s [6,918-14,593] | 1.20 ms | 1.82 ms | batch 16 |
| NATS request/reply 64 B | 94,745 req/s [52,895-128,333] | 116 us | 352 us | window 32 |
| NATS request/reply 64 B, 1 in flight | 20,292 req/s [18,924-20,989] | 45 us | 106 us | window 1 |
| NATS fanout 64 B | 826,817 msg/s [813,782-868,966] | 298 us | 506 us | batch 64, fanout 4 |
| Redis PING | 25,815 ops/s [24,878-25,926] | 34 us | 78 us | window 1 |
| Redis SET 64 B, 1 in flight | 25,499 ops/s [23,554-25,572] | 35 us | 107 us | window 1 |
| Redis SET 64 B, depth 16 | 193,781 ops/s [121,950-196,321] | 61 us | 169 us | window 16 |
| Redis SET 64 B, depth 32 | 307,462 ops/s [303,494-315,947] | 63 us | 200 us | window 32 |
| Redis GET 64 B, 1 in flight | 24,134 ops/s [23,969-24,857] | 38 us | 82 us | window 1 |
| Redis GET 64 B, depth 16 | 185,893 ops/s [185,081-190,048] | 64 us | 156 us | window 16 |
| Redis GET 64 B, depth 32 | 308,975 ops/s [300,781-313,875] | 65 us | 143 us | window 32 |
| Redis pub/sub 64 B | 200,641 msg/s [199,103-215,226] | 96 us | 236 us | window 32 |
| MQ publish QoS 0, 64 B | 886,714 msg/s [815,788-896,314] | 132 us | 317 us | batch 128 |
| MQ publish QoS 1, 64 B | 345,574 msg/s [331,882-416,916] | 78 us | 224 us | window 64 |
| MQ deliver 64 B | 457,718 msg/s [277,420-462,438] | 81 us | 189 us | window 64 |

- GET depth 16 is 185,893 ops/s against SET depth 16 at 193,781 ops/s.
- Mock runs are short, so NATS publish 64 KiB, NATS request/reply, Redis SET depth 16, and MQ deliver rows have wide ranges.

## Services

| Scenario | Throughput median [range] | p50 | p99 | Config |
|---|---:|---:|---:|---|
| HTTP GET 1 KiB | 17,950 req/s [17,894-18,077] | 51 us | 138 us | 1 in flight |
| HTTP GET 1 KiB concurrent | 51,186 req/s [50,897-51,547] | 146 us | 297 us | window 8 |
| HTTP POST 64 KiB | 8,777 req/s [8,624-9,126] | 100 us | 257 us | 1 in flight |
| HTTP POST 64 KiB concurrent | 23,214 req/s [23,049-23,298] | 330 us | 769 us | window 8 |
| HTTP GET 256 KiB | 4,082 req/s [3,970-4,087] | 150 us | 684 us | 1 in flight |
| RPC call small | 16,537 req/s [16,470-16,617] | 55 us | 149 us | 1 in flight |
| RPC call small concurrent | 49,753 req/s [49,397-49,852] | 303 us | 544 us | window 16 |
| RPC batch 10 calls | 9,205 batches/s [8,980-9,252] | 99 us | 227 us | 10 calls per batch |
| RPC notify | 17,227 req/s [17,014-17,585] | 52 us | 146 us | 1 in flight |
| WebSocket echo text 64 B | 337,471 msg/s [337,012-341,037] | 45 us | 110 us | window 16 |
| WebSocket echo binary 64 B | 339,111 msg/s [332,441-340,600] | 45 us | 107 us | window 16 |
| WebSocket echo text 4 KiB | 182,105 msg/s [178,833-182,302] | 84 us | 189 us | window 16 |
| RTC data channel echo 1 KiB | 29,450 msg/s [28,883-30,419] | 533 us | 755 us | in-process peers, window 16 |
| RTC peer open/close cycle | 160 cycle/s [154-162] | 6.15 ms | 7.10 ms | in-process, connect 6.02 ms, teardown 223 us |

- HTTP GET 256 KiB has a residual p99.9 tail: p50 is 150 us, p99 is 684 us, and p99.9 is 15.1 ms.
  - The tail reproduces with Lua GC stopped on both client and server and with a single-threaded Python server, so it is a Windows loopback artifact rather than a Selenite defect.
- RTC echo runs both peers on one Lua runtime with 1 KiB payloads, while WebSocket rows use separate processes and smaller payloads.
- RTC cycle time is dominated by the libdatachannel DTLS/SCTP handshake, with connect averaging 6.02 ms and teardown averaging 223 us.

## Compute primitives

Buffer u32 and u64 rows perform four Lua calls per operation, so their times reflect dispatch overhead and report no bandwidth.

| Scenario | Throughput median [range] | Time/op | Payload rate |
|---|---:|---:|---:|
| Buffer u32 seek/write/seek/read | 3.73M ops/s [3.70M-3.73M] | 268.4 ns/op | n/a |
| Buffer u64 seek/write/seek/read | 3.75M ops/s [3.71M-3.80M] | 266.8 ns/op | n/a |
| Buffer string write+read 4 KiB | 433,465 ops/s [422,481-440,671] | 2.31 us/op | 3.55 GB/s |
| Buffer string write+read 64 KiB | 29,624 ops/s [28,244-30,202] | 33.76 us/op | 3.88 GB/s |
| Buffer hex encode 64 B | 5.76M ops/s [5.73M-5.81M] | 173.6 ns/op | 368.70 MB/s |
| Buffer base64 encode 64 B | 6.19M ops/s [6.15M-6.21M] | 161.5 ns/op | 396.35 MB/s |
| Codecs base64 decode 4 KiB | 607,653 ops/s [607,422-613,009] | 1.65 us/op | 2.49 GB/s |
| Codecs base64 decode 64 KiB | 37,348 ops/s [37,264-37,632] | 26.78 us/op | 2.45 GB/s |
| Codecs hex decode 64 KiB | 17,813 ops/s [17,746-17,996] | 56.14 us/op | 1.17 GB/s |
| Codecs JSON encode array 64 KiB | 3,163 ops/s [2,941-3,273] | 316.2 us/op | 207.26 MB/s |
| Codecs JSON decode array 64 KiB | 3,242 ops/s [3,208-3,246] | 308.5 us/op | 212.46 MB/s |
| Codecs JSON decode object 1 KiB | 62,114 ops/s [61,053-64,852] | 16.10 us/op | 63.23 MB/s |
| Codecs XML parse element+attribute | 89,921 ops/s [86,919-89,983] | 11.12 us/op | 90.28 MB/s |
| Codecs CSV decode 64 rows | 43,662 ops/s [43,303-43,716] | 22.90 us/op | 114.57 MB/s |
| Codecs form decode 22 fields | 513,791 ops/s [513,602-521,404] | 1.95 us/op | 230.69 MB/s |
| Sodium SHA-256 1 KiB | 361,398 ops/s [359,967-361,971] | 2.77 us/op | 370.07 MB/s |
| Sodium SHA-256 64 KiB | 6,156 ops/s [6,071-6,160] | 162.5 us/op | 403.41 MB/s |
| Sodium HMAC-SHA256 1 KiB | 296,852 ops/s [294,364-299,822] | 3.37 us/op | 303.98 MB/s |
| Sodium secretbox enc+dec 1 KiB | 347,192 ops/s [341,939-350,830] | 2.88 us/op | 711.05 MB/s |
| Sodium secretbox enc+dec 64 KiB | 8,848 ops/s [8,829-8,939] | 113.0 us/op | 1.16 GB/s |
| Sodium sign+verify 1 KiB | 10,925 ops/s [10,767-11,012] | 91.53 us/op | 22.37 MB/s |
| Sodium randombytes 32 B | 6.48M ops/s [6.41M-6.51M] | 154.3 ns/op | 207.41 MB/s |
| Sodium AEAD ChaCha20 enc+dec 1 KiB | 503,381 ops/s [501,260-506,478] | 1.99 us/op | 1.03 GB/s |
| Sodium AEAD XChaCha20 enc+dec 1 KiB | 466,425 ops/s [462,905-468,499] | 2.14 us/op | 955.24 MB/s |
| Sodium AEAD AES-256-GCM enc+dec 1 KiB | 1.47M ops/s [1.47M-1.48M] | 679.5 ns/op | 3.01 GB/s |
| Sodium AEAD AEGIS-256 enc+dec 1 KiB | 2.20M ops/s [2.20M-2.23M] | 454.0 ns/op | 4.51 GB/s |

## Limits

- These are single-host loopback smoke results, not production capacity proof.
- Broker rows use mocks, and the HTTP/1 client harness is single-threaded.
- The HTTP GET 256 KiB tail reproduces with non-Selenite loopback servers and is environmental.
- Absolute throughput varies with background load, so compare rows from the same run.