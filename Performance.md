# Performance

Smoke benchmark results for `v0.7.3-pre` on Windows 11 x86-64 Release, recorded on `12/21/2026`.

## Method

- Host is Intel Core i9-12900K, 16 cores and 24 threads, 32 GiB RAM, Windows 11 Pro 10.0.26100.
- Build is the default Release preset with TLS, HTTP/2, zlib, Brotli, zstd, sodium, and WebRTC.
- Core rows use one runtime worker, `cpu_pool=off`, loopback networking, and one process unless noted.
- Rows report the median of three runs, with `[min-max]` ranges for throughput.
- Process CPU covers every thread including the load generator, while worker CPU covers runtime I/O and CPU pool threads only.
- RSS is current working set at scenario end, reported as the median of three fresh processes per scenario.
- Broker rows use a Lua protocol mock over loopback, not real NATS, Redis, or MQTT servers.
- Service rows use a separate Selenite process over loopback.
  - RTC peers share one Lua runtime.
- HTTP/1 and HTTP/2 clients validate status 200 and the `ok` body.

## Core

| Scenario | Throughput median [range] | p50 | p99 | Process CPU us/op | Worker CPU us/op | Allocs/op | Config |
|---|---:|---:|---:|---:|---:|---:|---|
| Raw TCP small | 342,203 msg/s [342,055-344,690] | 46 us | 69 us | 2.81 | 2.81 | 2.00 | 64 B, window 16 |
| Raw TCP 64 KiB | 14,664 msg/s [14,133-14,724] | 279 us | 427 us | 70.31 | 70.31 | 2.67 | window 4 |
| HTTP/1 low | 95,180 req/s [93,371-95,282] | 41 us | 82 us | 15.62 | 8.59 | 4.00 | 4 connections |
| HTTP/1 medium | 95,704 req/s [94,692-96,498] | 326 us | 604 us | 18.75 | 9.38 | 4.00 | 32 connections |
| HTTP/1 large response | 10,785 req/s [8,636-10,960] | 101 us | 165 us | 109.38 | 78.12 | 5.01 | 128 KiB, 1 in flight |
| HTTP/1 gzip response | 403 req/s [401-404] | 39.6 ms | 42.9 ms | 2,468.75 | 2,453.12 | 16.07 | 128 KiB, 16 concurrent |
| HTTP/1 large request | 5,833 req/s [5,593-6,086] | 223 us | 343 us | 218.75 | 156.25 | 12.01 | 256 KiB, 1 in flight |
| HTTP/1 gzip request | 1,576 req/s [1,570-1,576] | 10.1 ms | 11.1 ms | 679.69 | 625.00 | 13.03 | 256 KiB decoded, 16 concurrent |
| HTTP/2 TLS | 169,473 req/s [169,013-170,207] | 81 us | 141 us | 6.25 | 3.12 | 19.07 | 1 connection, 16 streams |
| HTTP/2 gzip response | 389 req/s [388-389] | 40.6 ms | 61.4 ms | 2,625.00 | 2,562.50 | 53.46 | 128 KiB |
| HTTP/2 gzip request | 1,085 req/s [1,078-1,094] | 14.4 ms | 30.6 ms | 953.12 | 890.62 | 52.79 | 256 KiB decoded |
| WebSocket echo | 404,169 msg/s [399,216-423,781] | 36 us | 111 us | 4.69 | 2.34 | 3.72 | 64 B, window 16 |
| HTTP stream | 543 streams/s [525-563], 2.12 GiB/s | 28.6 ms | 28.7 ms | 1,953.12 | 0.00 | 118.88 | 16 streams x 4 MiB |
| HTTP stream gzip | 15.2 streams/s [15.1-15.3], 60.8 MiB/s | 1.04 s | 1.05 s | 67,382.81 | 2,929.69 | 352.69 | 64 MiB incompressible |
| Callback queue 1 producer | 10.37M callbacks/s [9.87M-12.25M] | 15 us | 453 us | 0.16 | 0.00 | 0.01 | 1 producer |
| Callback queue 4 producers | 7.13M callbacks/s [7.12M-7.74M] | 24 us | 505 us | 0.66 | 0.00 | 0.01 | 4 producers |
| Shutdown | 3,648 shutdowns/s [3,589-3,665] | 271 us | 363 us | 312.50 | n/a | 16.00 | 8 connections, 2,500 callbacks |

- HTTP/1 4 to 32 connections is saturation, not scaling.
  - Throughput stays flat while p50 scales 8x, matching Little's law.
- HTTP/1 uses one TCP connection per in-flight request while HTTP/2 multiplexes 16 streams on one TLS connection.
  - Cross-row rates are not directly comparable.
- HTTP stream rows send 16 streams of 4 MiB each, 64 MiB total, from one writer thread.
  - Latency is stream completion from request start, not per chunk.
  - Gzip stream payload is incompressible.
- Windows thread CPU accounting is quantized to the 15.6 ms tick, so the HTTP stream worker CPU median can read 0.00.
- Gzip response p50 is about 16 times the 2.45 ms per-request CPU because compression runs inline on one worker when `cpu_pool=off`.
- Four callback producers are slower than one because they contend on the runtime callback queue mutex.
- Shutdown worker CPU is not reported because runtime threads join before the end mark.

## Gzip with `cpu_pool=auto`

`cpu_pool=auto` uses 4 workers on this host.

| Scenario | `cpu_pool=off` | off p50 | `cpu_pool=auto` [range] | auto p50 | auto Worker CPU us/op |
|---|---:|---:|---:|---:|---:|
| HTTP/1 gzip response 128 KiB | 403 req/s | 39.6 ms | 1,587 req/s [1,586-1,604] | 9.92 ms | 2,539.06 |
| HTTP/1 gzip request 256 KiB decoded | 1,576 req/s | 10.1 ms | 7,379 req/s [7,289-7,436] | 2.10 ms | 585.94 |
| HTTP/2 gzip response 128 KiB | 389 req/s | 40.6 ms | 1,586 req/s [1,572-1,592] | 9.92 ms | 2,703.12 |
| HTTP/2 gzip request 256 KiB decoded | 1,085 req/s | 14.4 ms | 2,587 req/s [2,482-2,745] | 5.71 ms | 890.62 |
| HTTP stream gzip 64 MiB | 15.2 streams/s | 1.04 s | 58.6 streams/s [58.1-59.8], 234 MiB/s | 270 ms | 69,335.94 |

## Memory

- Raw TCP, WebSocket, shutdown, and non-gzip HTTP/1 rows range from 7.5 MB to 8.3 MB.
- HTTP/2 and gzip rows range from 9.5 MB to 15.8 MB.
- Stream rows are 9.6 MB to 9.9 MB, and callback queue rows are 13.0 MB to 13.2 MB.

## Broker clients (mock)

These rows use a loopback Lua mock broker, not real broker servers.\
Rows marked `batch` report batch completion latency.

| Scenario | Throughput median [range] | p50 | p99 | Config |
|---|---:|---:|---:|---|
| NATS publish 64 B | 697,101 msg/s [675,062-728,220] | 345 us | 711 us | batch 256 |
| NATS publish 4 KiB | 114,873 msg/s [108,722-118,967] | 539 us | 751 us | batch 64 |
| NATS publish 64 KiB | 12,899 msg/s [6,514-14,412] | 1,216 us | 1,987 us | batch 16 |
| NATS request/reply 64 B | 132,275 req/s [130,055-137,452] | 112 us | 302 us | window 32 |
| NATS request/reply 64 B, 1 in flight | 21,034 req/s [20,602-21,193] | 45 us | 70 us | window 1 |
| NATS fanout 64 B | 862,786 msg/s [699,926-869,875] | 297 us | 412 us | batch 64, fanout 4 |
| Redis PING | 25,668 ops/s [24,148-25,688] | 35 us | 91 us | window 1 |
| Redis SET 64 B, 1 in flight | 24,370 ops/s [23,904-25,764] | 37 us | 112 us | window 1 |
| Redis SET 64 B, depth 16 | 197,697 ops/s [195,448-200,031] | 62 us | 123 us | window 16 |
| Redis SET 64 B, depth 32 | 207,154 ops/s [197,076-321,880] | 63 us | 156 us | window 32 |
| Redis GET 64 B, 1 in flight | 25,036 ops/s [24,177-25,169] | 38 us | 70 us | window 1 |
| Redis GET 64 B, depth 16 | 189,658 ops/s [180,456-191,408] | 65 us | 131 us | window 16 |
| Redis GET 64 B, depth 32 | 320,292 ops/s [304,707-324,133] | 63 us | 130 us | window 32 |
| Redis pub/sub 64 B | 208,969 msg/s [145,508-222,063] | 93 us | 224 us | window 32 |
| MQ publish QoS 0, 64 B | 914,015 msg/s [784,079-935,154] | 131 us | 243 us | batch 128 |
| MQ publish QoS 1, 64 B | 339,127 msg/s [308,228-402,657] | 77 us | 185 us | window 64 |
| MQ deliver 64 B | 450,880 msg/s [447,368-479,377] | 81 us | 189 us | window 64 |

- GET depth 16 is 189,658 ops/s against SET depth 16 at 197,697 ops/s.
- Mock runs are short, so NATS 64 KiB publish and some Redis rows have wide ranges.

## Services

| Scenario | Throughput median [range] | p50 | p99 | Config |
|---|---:|---:|---:|---|
| HTTP GET 1 KiB | 16,822 req/s [16,516-17,149] | 54 us | 141 us | 1 in flight |
| HTTP GET 1 KiB concurrent | 41,695 req/s [41,059-42,316] | 181 us | 343 us | window 8 |
| HTTP POST 64 KiB | 8,026 req/s [7,856-8,553] | 114 us | 273 us | 1 in flight |
| HTTP POST 64 KiB concurrent | 20,575 req/s [20,419-21,646] | 351 us | 829 us | window 8 |
| HTTP GET 256 KiB | 4,262 req/s [3,574-4,315] | 159 us | 618 us | 1 in flight |
| RPC call small | 15,100 req/s [14,792-15,235] | 61 us | 163 us | 1 in flight |
| RPC call small concurrent | 39,965 req/s [39,181-40,199] | 376 us | 666 us | window 16 |
| RPC batch 10 calls | 8,589 batches/s [8,530-8,617] | 105 us | 243 us | 10 calls per batch |
| RPC notify | 15,715 req/s [15,640-15,898] | 58 us | 160 us | 1 in flight |
| WebSocket echo text 64 B | 335,742 msg/s [329,648-346,545] | 45 us | 114 us | window 16 |
| WebSocket echo binary 64 B | 329,338 msg/s [316,476-331,436] | 46 us | 122 us | window 16 |
| WebSocket echo text 4 KiB | 180,028 msg/s [178,803-181,048] | 85 us | 191 us | window 16 |
| RTC data channel echo 1 KiB | 25,431 msg/s [25,041-25,845] | 612 us | 962 us | in-process peers, window 16 |
| RTC peer open/close cycle | 1.0 cycle/s | 1.020 s | 1.023 s | in-process, connect 1.019 s, teardown 0.3 ms |

- HTTP GET 256 KiB has a residual p99.9 tail: p50 is 159 us, p99 is 618 us, and p99.9 is 14.8 ms.
  - The tail reproduces with Lua GC stopped on both client and server and with a single-threaded Python server, so it is a Windows loopback artifact rather than a Selenite defect.
- RTC echo runs both peers on one Lua runtime with 1 KiB payloads, while WebSocket rows use separate processes and smaller payloads.
- RTC cycle time is dominated by the libdatachannel DTLS/SCTP handshake.
  - ICE connects in milliseconds and channel open completes near 1.02 s, not from a benchmark timeout.

## Compute primitives

Buffer u32 and u64 rows perform four Lua calls per operation, so their times reflect dispatch overhead and report no bandwidth.

| Scenario | Throughput median [range] | Time/op | Payload rate |
|---|---:|---:|---:|
| Buffer u32 seek/write/seek/read | 3.75M ops/s [3.69M-3.78M] | 267 ns | n/a |
| Buffer u64 seek/write/seek/read | 3.64M ops/s [3.62M-3.67M] | 275 ns | n/a |
| Buffer string write+read 4 KiB | 440,402 ops/s [420,691-447,188] | 2.27 us | 3.61 GB/s |
| Buffer string write+read 64 KiB | 29,943 ops/s [29,845-30,379] | 33.40 us | 3.92 GB/s |
| Buffer hex encode 64 B | 5.68M ops/s [5.65M-5.69M] | 176 ns | 363 MB/s |
| Buffer base64 encode 64 B | 5.99M ops/s [5.94M-6.00M] | 167 ns | 383 MB/s |
| Codecs base64 decode 4 KiB | 594,348 ops/s [587,845-599,990] | 1.68 us | 2.43 GB/s |
| Codecs base64 decode 64 KiB | 37,906 ops/s [37,567-38,005] | 26.38 us | 2.48 GB/s |
| Codecs hex decode 64 KiB | 17,725 ops/s [17,638-17,907] | 56.42 us | 1.16 GB/s |
| Codecs JSON encode array 64 KiB | 3,156 ops/s [3,156-3,255] | 316.8 us | 207 MB/s |
| Codecs JSON decode array 64 KiB | 3,001 ops/s [2,858-3,003] | 333.3 us | 197 MB/s |
| Codecs JSON decode object 1 KiB | 57,196 ops/s [55,669-63,079] | 17.48 us | 58 MB/s |
| Codecs XML parse element+attribute | 87,254 ops/s [72,734-90,998] | 11.46 us | 88 MB/s |
| Codecs CSV decode 64 rows | 42,386 ops/s [28,697-42,576] | 23.59 us | 111 MB/s |
| Codecs form decode 22 fields | 491,461 ops/s [450,352-499,517] | 2.03 us | 221 MB/s |
| Sodium SHA-256 1 KiB | 373,283 ops/s [369,997-373,572] | 2.68 us | 382 MB/s |
| Sodium SHA-256 64 KiB | 6,416 ops/s [6,406-6,418] | 155.9 us | 420 MB/s |
| Sodium HMAC-SHA256 1 KiB | 304,746 ops/s [301,078-306,631] | 3.28 us | 312 MB/s |
| Sodium secretbox enc+dec 1 KiB | 340,395 ops/s [336,856-340,452] | 2.94 us | 697 MB/s |
| Sodium secretbox enc+dec 64 KiB | 8,769 ops/s [8,697-8,773] | 114.0 us | 1.15 GB/s |
| Sodium sign+verify 1 KiB | 11,686 ops/s [11,612-11,705] | 85.57 us | 24 MB/s |
| Sodium randombytes 32 B | 6.29M ops/s [6.28M-6.36M] | 159 ns | 201 MB/s |
| Sodium AEAD ChaCha20 enc+dec 1 KiB | 484,935 ops/s [480,571-489,539] | 2.06 us | 993 MB/s |
| Sodium AEAD XChaCha20 enc+dec 1 KiB | 454,664 ops/s [451,206-457,180] | 2.20 us | 931 MB/s |
| Sodium AEAD AES-256-GCM enc+dec 1 KiB | 1.45M ops/s [1.44M-1.45M] | 688 ns | 2.98 GB/s |
| Sodium AEAD AEGIS-256 enc+dec 1 KiB | 1.71M ops/s [1.70M-1.73M] | 585 ns | 3.50 GB/s |

## Limits

- These are single-host loopback smoke results, not production capacity proof.
- Broker rows use mocks, and the HTTP/1 client harness is single-threaded.
- The HTTP GET 256 KiB tail reproduces with non-Selenite loopback servers and is environmental.