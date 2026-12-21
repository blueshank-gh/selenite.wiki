# Performance

Smoke benchmark results for `v0.7.2-pre` on Windows 11 x86-64 Release, recorded on `12/21/2026`.

## Method

- Host is Intel Core i9-12900K, 16 cores and 24 threads, 32 GiB RAM, Windows 11 Pro 10.0.26100.
- Build is the default Release preset with TLS, HTTP/2, zlib, sodium, and WebRTC.
- Core rows use one runtime worker, `cpu_pool=off`, loopback networking, and one process unless noted.
- Rows report the median of three runs, with `[min-max]` ranges for throughput.
- Process CPU covers every thread including the load generator, while worker CPU covers runtime I/O and CPU pool threads only.
- RSS is current working set at scenario end from one fresh process per scenario.
- Broker rows use a Lua protocol mock over loopback, not real NATS, Redis, or MQTT servers.
- Service rows use a separate Selenite process over loopback. RTC peers share one Lua runtime.
- HTTP/1 and HTTP/2 clients validate status 200 and the `ok` body.

## Core

| Scenario | Throughput median [range] | p50 | p99 | Process CPU us/op | Worker CPU us/op | Allocs/op | Config |
|---|---:|---:|---:|---:|---:|---:|---|
| Raw TCP small | 248,201 msg/s [246,450-272,233] | 57 us | 158 us | 3.44 | 3.44 | 2.13 | 64 B, window 16 |
| Raw TCP 64 KiB | 24,051 msg/s [23,959-24,329] | 157 us | 280 us | 39.06 | 39.06 | 2.00 | window 4 |
| HTTP/1 low | 82,892 req/s [82,756-84,049] | 46 us | 102 us | 21.88 | 10.94 | 3.00 | 4 connections |
| HTTP/1 medium | 82,682 req/s [82,344-83,497] | 368 us | 669 us | 21.88 | 11.72 | 3.01 | 32 connections |
| HTTP/1 large response | 14,104 req/s [10,640-14,198] | 58 us | 148 us | 78.12 | 46.88 | 4.01 | 128 KiB, 1 in flight |
| HTTP/1 gzip response | 377 req/s [376-378] | 42.4 ms | 44.1 ms | 2,633 | 2,602 | 17.07 | 128 KiB, 16 concurrent |
| HTTP/1 large request | 5,889 req/s [5,790-6,298] | 95 us | 443 us | 210.94 | 148.44 | 11.01 | 256 KiB, 1 in flight |
| HTTP/1 gzip request | 1,542 req/s [1,521-1,565] | 10.3 ms | 12.4 ms | 671.88 | 640.62 | 13.03 | 256 KiB decoded, 16 concurrent |
| HTTP/2 TLS | 154,330 req/s [152,658-158,472] | 85 us | 200 us | 7.81 | 4.69 | 18.07 | 1 connection, 16 streams |
| HTTP/2 gzip response | 355 req/s [354-356] | 43.9 ms | 68.9 ms | 2,953 | 2,781 | 53.44 | 128 KiB |
| HTTP/2 gzip request | 1,037 req/s [1,026-1,053] | 14.5 ms | 30.5 ms | 984.38 | 906.25 | 50.83 | 256 KiB decoded |
| WebSocket echo | 370,589 msg/s [365,647-375,203] | 38 us | 104 us | 6.25 | 3.12 | 3.64 | 64 B, window 16 |
| HTTP stream | 443 streams/s [428-448], 1.73 GiB/s | 34.7 ms | 34.8 ms | 4,882.81 | 1,953.12 | 121.38 | 16 streams x 4 MiB |
| HTTP stream gzip | 14.4 streams/s [14.3-14.5], 57.6 MiB/s | 1.10 s | 1.11 s | 73,242.19 | 1,953.12 | 353.81 | 64 MiB incompressible |
| Callback queue 1 producer | 12.94M callbacks/s [11.80M-14.21M] | 38 us | 411 us | 0.16 | 0.00 | 0.02 | 1 producer |
| Callback queue 4 producers | 8.61M callbacks/s [7.95M-9.16M] | 21 us | 364 us | 0.55 | 0.00 | 0.02 | 4 producers |
| Shutdown | 2,487 shutdowns/s [2,472-2,505] | 392 us | 581 us | 312.50 | n/a | 16.00 | 8 connections, 2,500 callbacks |

- HTTP/1 4 to 32 connections is saturation, not scaling. Throughput stays flat while p50 scales 8x, matching Little's law.
- Raising HTTP/1 server workers from 1 to 4 gave 71,991, 78,623, and 77,186 req/s, so the single-threaded HTTP/1 client is also a ceiling in this harness.
- HTTP/1 uses one TCP connection per in-flight request while HTTP/2 multiplexes 16 streams on one TLS connection. Cross-row rates are not directly comparable.
- HTTP stream rows send 16 streams of 4 MiB each, 64 MiB total, from one writer thread. Latency is stream completion from request start, not per chunk. Gzip stream payload is incompressible.
- Gzip response p50 is about 16 times the 2.63 ms per-request CPU because compression runs inline on one worker when `cpu_pool=off`.
- Four callback producers are slower than one because they contend on the runtime callback queue mutex.
- Shutdown worker CPU is not reported because runtime threads join before the end mark.

## Gzip with `cpu_pool=auto`

`cpu_pool=auto` uses 4 workers on this host.

| Scenario | `cpu_pool=off` | off p50 | `cpu_pool=auto` [range] | auto p50 | auto Worker CPU us/op |
|---|---:|---:|---:|---:|---:|
| HTTP/1 gzip response 128 KiB | 377 req/s | 42.4 ms | 1,512 req/s [1,507-1,525] | 10.3 ms | 2,648 |
| HTTP/1 gzip request 256 KiB decoded | 1,542 req/s | 10.3 ms | 7,091 req/s [6,678-7,130] | 2.19 ms | 625.00 |
| HTTP/2 gzip response 128 KiB | 355 req/s | 43.9 ms | 1,494 req/s [1,489-1,523] | 10.3 ms | 2,718.75 |
| HTTP/2 gzip request 256 KiB decoded | 1,037 req/s | 14.5 ms | 2,358 req/s [2,349-2,564] | 5.98 ms | 812.50 |
| HTTP stream gzip 64 MiB | 14.4 streams/s | 1.10 s | 57.8 streams/s, 231 MiB/s | 273 ms | 68,359.38 |

## Memory

- Raw TCP, WebSocket, shutdown, and HTTP/1 rows range from 6.6 MB to 8.3 MB.
- HTTP/2 and gzip rows range from 8.8 MB to 14.6 MB.
- Stream rows are 8.9 MB to 9.3 MB, and callback queue rows are 14.1 MB.
- The earlier 83.5 MB figure was lifetime peak RSS across multiple scenarios and is not a per-scenario value.

## Broker clients (mock)

These rows use a loopback Lua mock broker, not real broker servers. Rows marked `batch` report batch completion latency.

| Scenario | Throughput median [range] | p50 | p99 | Config |
|---|---:|---:|---:|---|
| NATS publish 64 B | 565,365 msg/s [540,365-576,751] | 428 us | 738 us | batch 256 |
| NATS publish 4 KiB | 167,411 msg/s [158,115-175,507] | 369 us | 514 us | batch 64 |
| NATS publish 64 KiB | 26,564 msg/s [25,727-26,848] | 577 us | 863 us | batch 16 |
| NATS request/reply 64 B | 124,407 req/s [89,610-127,253] | 135 us | 309 us | window 32 |
| NATS request/reply 64 B, 1 in flight | 18,892 req/s [16,726-19,248] | 48 us | 111 us | window 1 |
| NATS fanout 64 B | 777,781 msg/s [699,085-778,898] | 317 us | 483 us | batch 64, fanout 4 |
| Redis PING | 23,558 ops/s [23,411-23,925] | 38 us | 98 us | window 1 |
| Redis SET 64 B, 1 in flight | 22,785 ops/s [21,914-24,163] | 38 us | 107 us | window 1 |
| Redis SET 64 B, depth 16 | 118,680 ops/s [102,261-126,845] | 69 us | 185 us | window 16 |
| Redis SET 64 B, depth 32 | 171,404 ops/s [169,037-178,008] | 79 us | 200 us | window 32 |
| Redis GET 64 B, 1 in flight | 24,039 ops/s [23,469-24,344] | 37 us | 86 us | window 1 |
| Redis GET 64 B, depth 16 | 161,917 ops/s [160,475-163,652] | 68 us | 164 us | window 16 |
| Redis GET 64 B, depth 32 | 134,071 ops/s [81,933-166,859] | 81 us | 223 us | window 32 |
| Redis pub/sub 64 B | 182,272 msg/s [172,784-186,236] | 110 us | 192 us | window 32 |
| MQ publish QoS 0, 64 B | 813,320 msg/s [810,760-837,457] | 146 us | 284 us | batch 128 |
| MQ publish QoS 1, 64 B | 316,438 msg/s [265,398-343,776] | 93 us | 256 us | window 64 |
| MQ deliver 64 B | 301,591 msg/s [199,325-434,137] | 91 us | 227 us | window 64 |

- The earlier Redis GET depth 16 anomaly did not reproduce. GET depth 16 is 161,917 ops/s against SET depth 16 at 118,680 ops/s.
- Mock runs are short, so Redis and MQ ranges remain wide.

## Services

| Scenario | Throughput median [range] | p50 | p99 | Config |
|---|---:|---:|---:|---|
| HTTP GET 1 KiB | 16,274 req/s [15,817-16,344] | 56 us | 141 us | 1 in flight |
| HTTP GET 1 KiB concurrent | 38,931 req/s [38,014-39,092] | 191 us | 384 us | window 8 |
| HTTP POST 64 KiB | 7,186 req/s [7,084-7,574] | 125 us | 291 us | 1 in flight |
| HTTP POST 64 KiB concurrent | 17,162 req/s [16,890-17,709] | 435 us | 907 us | window 8 |
| HTTP GET 256 KiB | 2,789 req/s [2,329-3,075] | 186 us | 8.35 ms | 1 in flight |
| RPC call small | 13,743 req/s [13,252-14,177] | 63 us | 181 us | 1 in flight |
| RPC call small concurrent | 35,454 req/s [34,061-36,739] | 419 us | 839 us | window 16 |
| RPC batch 10 calls | 7,286 batches/s [6,818-7,604] | 125 us | 260 us | 10 calls per batch |
| RPC notify | 12,063 req/s [10,282-14,726] | 70 us | 177 us | 1 in flight |
| WebSocket echo text 64 B | 277,959 msg/s [272,862-281,988] | 54 us | 135 us | window 16 |
| WebSocket echo binary 64 B | 282,422 msg/s [249,121-283,566] | 53 us | 138 us | window 16 |
| WebSocket echo text 4 KiB | 138,915 msg/s [136,686-139,042] | 110 us | 237 us | window 16 |
| RTC data channel echo 1 KiB | 25,120 msg/s [24,805-25,467] | 618 us | 953 us | in-process peers, window 16 |
| RTC peer open/close cycle | 1.0 cycle/s | 1.016 s | 1.021 s | in-process, connect 1.017 s, teardown 0.3 ms |

- HTTP GET 256 KiB has a residual tail: p50 is 186 us, p99 is 8.35 ms, and p99.9 is 19.3 ms. The tail reproduces with Lua GC stopped on both client and server and with a single-threaded Python server, so it is a Windows loopback artifact rather than a Selenite defect.
- RTC echo runs both peers on one Lua runtime with 1 KiB payloads, while WebSocket rows use separate processes and smaller payloads.
- RTC cycle time is dominated by the libdatachannel DTLS/SCTP handshake. ICE connects in milliseconds and channel open completes near 1.01 s, not from a benchmark timeout.

## Compute primitives

Buffer u32 and u64 rows perform four Lua calls per operation, so their times reflect dispatch overhead and report no bandwidth.

| Scenario | Throughput median [range] | Time/op | Payload rate |
|---|---:|---:|---:|
| Buffer u32 seek/write/seek/read | 3.68M ops/s [3.62M-3.72M] | 276 ns | n/a |
| Buffer u64 seek/write/seek/read | 3.64M ops/s [3.60M-3.69M] | 278 ns | n/a |
| Buffer string write+read 4 KiB | 432,085 ops/s [418,620-441,594] | 2.39 us | 3.43 GB/s |
| Buffer string write+read 64 KiB | 31,231 ops/s [29,505-31,510] | 33.89 us | 3.87 GB/s |
| Buffer hex encode 64 B | 5.75M ops/s [5.73M-5.82M] | 174 ns | 368 MB/s |
| Buffer base64 encode 64 B | 6.05M ops/s [6.02M-6.13M] | 166 ns | 385 MB/s |
| Codecs base64 decode 4 KiB | 310,967 ops/s [310,195-311,786] | 3.22 us | 1.27 GB/s |
| Codecs base64 decode 64 KiB | 19,931 ops/s [19,072-20,004] | 52.4 us | 1.25 GB/s |
| Codecs hex decode 64 KiB | 13,767 ops/s [13,441-13,817] | 72.4 us | 906 MB/s |
| Codecs JSON encode array 64 KiB | 3,147 ops/s [3,113-3,183] | 314 us | 209 MB/s |
| Codecs JSON decode array 64 KiB | 3,051 ops/s [3,011-3,081] | 332 us | 197 MB/s |
| Codecs JSON decode object 1 KiB | 62,133 ops/s [61,387-62,832] | 16.3 us | 62 MB/s |
| Codecs XML parse element+attribute | 76,701 ops/s [75,510-77,002] | 13.0 us | 77 MB/s |
| Codecs CSV decode 64 rows | 25,694 ops/s [25,409-26,228] | 38.1 us | 69 MB/s |
| Codecs form decode 22 fields | 397,793 ops/s [394,560-397,881] | 2.51 us | 179 MB/s |
| Sodium SHA-256 1 KiB | 365,760 ops/s [365,592-367,178] | 2.72 us | 376 MB/s |
| Sodium SHA-256 64 KiB | 6,335 ops/s [6,275-6,388] | 157.9 us | 415 MB/s |
| Sodium HMAC-SHA256 1 KiB | 299,414 ops/s [291,320-301,155] | 3.43 us | 298 MB/s |
| Sodium secretbox enc+dec 1 KiB | 329,019 ops/s [326,106-330,639] | 3.07 us | 668 MB/s |
| Sodium secretbox enc+dec 64 KiB | 8,616 ops/s [8,595-8,680] | 116.4 us | 1.13 GB/s |
| Sodium sign+verify 1 KiB | 11,320 ops/s [11,266-11,486] | 88.8 us | 23 MB/s |
| Sodium randombytes 32 B | 6.09M ops/s [6.04M-6.29M] | 164 ns | 195 MB/s |
| Sodium AEAD ChaCha20 enc+dec 1 KiB | 455,870 ops/s [446,460-457,254] | 2.24 us | 914 MB/s |
| Sodium AEAD XChaCha20 enc+dec 1 KiB | 425,980 ops/s [414,498-429,650] | 2.41 us | 849 MB/s |
| Sodium AEAD AES-256-GCM enc+dec 1 KiB | 1.28M ops/s [1.26M-1.28M] | 779 ns | 2.63 GB/s |
| Sodium AEAD AEGIS-256 enc+dec 1 KiB | 1.43M ops/s [1.41M-1.44M] | 694 ns | 2.95 GB/s |

## Limits

- These are single-host loopback smoke results, not production capacity proof.
- Broker rows use mocks, and the HTTP/1 client harness is single-threaded.
- The HTTP GET 256 KiB tail reproduces with non-Selenite loopback servers and is environmental.