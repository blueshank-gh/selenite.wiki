# Performance

Combined benchmark run on Windows x86-64 Release - `v0.7.1-pre` as of `12/20/2026`.
Core suite uses one runtime worker, `cpu_pool=off`, one connection, and `cpu_budget=24`.
Feature benchmarks use LuaJIT with separate-process mocks/services over loopback, except RTC which runs both peers in-process.

## Core HTTP, TCP, WebSocket, and runtime

| Scenario | Throughput | p50 | p99 | CPU | Allocs/op |
|---|---:|---:|---:|---:|---:|
| Raw TCP small (64 B, window 16) | 260,279 msg/s | 58 us | 127 us | 3.75 us/op | 2.13 |
| Raw TCP 64 KiB (window 4) | 25,663 msg/s | 146 us | 305 us | 39.1 us/op | 2.01 |
| HTTP/1 low (4 concurrent) | 68,960 req/s | 55 us | 130 us | 25.0 us/op | 4.00 |
| HTTP/1 medium (32 concurrent) | 71,375 req/s | 437 us | 708 us | 26.6 us/op | 4.01 |
| HTTP/1 large response (128 KiB) | 13,659 req/s | 61 us | 146 us | 109 us/op | 21.01 |
| HTTP/1 gzip response (128 KiB, 16 concurrent) | 386 req/s | 41.33 ms | 42.95 ms | 2.56 ms/op | 23.07 |
| HTTP/1 large request (256 KiB) | 7,624 req/s | 90 us | 370 us | 203 us/op | 12.01 |
| HTTP/1 gzip request (256 KiB decoded, 16 concurrent) | 1,606 req/s | 9.70 ms | 13.57 ms | 633 us/op | 14.03 |
| HTTP/2 TLS (16 streams) | 163,551 req/s | 82 us | 199 us | 7.81 us/op | 17.07 |
| HTTP/2 gzip response (128 KiB) | 369 req/s | 42.46 ms | 68.22 ms | 2.75 ms/op | 47.32 |
| HTTP/2 gzip request (256 KiB decoded) | 1,091 req/s | 14.26 ms | 29.31 ms | 984 us/op | 50.80 |
| WebSocket echo (64 B, window 16) | 353,567 msg/s | 41 us | 87 us | 3.91 us/op | 3.66 |
| HTTP stream (64 MiB total) | 366 streams/s (1.43 GiB/s) | 42.63 ms | 42.69 ms | 2.93 ms/op | 104.31 |
| HTTP stream gzip (64 MiB total) | 113 streams/s (450 MiB/s) | 141.27 ms | 141.34 ms | 86.91 ms/op | 372.69 |
| Callback queue single producer | 15.64M callbacks/s | 18 us | 203 us | 0.08 us/op | 0.02 |
| Callback queue 4 producers | 8.98M callbacks/s | 17 us | 255 us | 0.35 us/op | 0.01 |
| Shutdown | 2,819 shutdowns/s | 347 us | 473 us | 1.02 ms/op | 16.00 |

RSS was 7.8 MB through HTTP/1, 15.5 MB at HTTP/2, and 83.5 MB after the streaming and callback queue scenarios.

## Broker clients: NATS, Redis, MQ

| Scenario | Throughput | p50 | p99 | Notes |
|---|---:|---:|---:|---|
| NATS publish 64 B | 580,919 msg/s | 429 us | 524 us | window=256 |
| NATS publish 4 KiB | 160,761 msg/s | 388 us | 471 us | window=64 |
| NATS publish 64 KiB | 28,750 msg/s | 534 us | 680 us | window=16 |
| NATS request/reply 64 B | 117,665 req/s | 160 us | 348 us | window=32 |
| NATS request/reply 64 B, 1 in flight | 18,317 req/s | 48 us | 127 us | window=1 |
| NATS fanout 64 B | 784,329 msg/s | 322 us | 371 us | fanout=4 |
| Redis PING | 23,824 ops/s | 37 us | 99 us | window=1 |
| Redis SET 64 B, 1 in flight | 22,587 ops/s | 38 us | 105 us | window=1 |
| Redis SET 64 B, depth 16 | 153,786 ops/s | 67 us | 142 us | window=16 |
| Redis SET 64 B, depth 32 | 231,005 ops/s | 80 us | 349 us | window=32 |
| Redis GET 64 B, 1 in flight | 22,378 ops/s | 38 us | 121 us | window=1 |
| Redis GET 64 B, depth 16 | 53,828 ops/s | 77 us | 245 us | window=16 |
| Redis GET 64 B, depth 32 | 220,355 ops/s | 89 us | 335 us | window=32 |
| Redis pub/sub 64 B | 168,762 msg/s | 116 us | 185 us | window=32 |
| MQ publish QoS 0, 64 B | 778,411 msg/s | 157 us | 364 us | window=128 |
| MQ publish QoS 1, 64 B | 371,162 msg/s | 91 us | 162 us | window=64 |
| MQ deliver 64 B | 321,023 msg/s | 115 us | 397 us | window=64 |

## Service clients: HTTP, RPC, WebSocket, RTC

| Scenario | Throughput | p50 | p99 | Notes |
|---|---:|---:|---:|---|
| HTTP GET 1 KiB | 15,566 req/s | 58 us | 149 us | 1 in flight |
| HTTP GET 1 KiB concurrent | 38,829 req/s | 192 us | 397 us | window=8 |
| HTTP POST 64 KiB | 7,444 req/s | 122 us | 288 us | 1 in flight |
| HTTP POST 64 KiB concurrent | 17,904 req/s | 423 us | 845 us | window=8 |
| HTTP GET 256 KiB | 2,602 req/s | 203 us | 8.71 ms | 1 in flight |
| RPC call small | 12,930 req/s | 65 us | 199 us | 1 in flight |
| RPC call small concurrent | 37,678 req/s | 395 us | 700 us | window=16 |
| RPC batch 10 calls | 7,682 batches/s | 119 us | 236 us | 10 calls per batch |
| RPC notify | 14,609 req/s | 62 us | 146 us | 1 in flight |
| WebSocket echo text 64 B | 288,726 msg/s | 53 us | 103 us | window=16 |
| WebSocket echo binary 64 B | 287,771 msg/s | 53 us | 129 us | window=16 |
| WebSocket echo text 4 KiB | 145,255 msg/s | 108 us | 178 us | window=16 |
| RTC data channel echo 1 KiB | 25,985 msg/s | 595 us | 991 us | in-process peers, window=16 |
| RTC peer open/close cycle | 1.0 cycle/s | 1.01 s | 1.01 s | in-process |

## Compute primitives: Buffer, Codecs, Sodium

| Scenario | Throughput | Time/op | Bandwidth |
|---|---:|---:|---:|
| Buffer u32 write+read | 3.65M ops/s | 274 ns | 29 MB/s |
| Buffer u64 write+read | 3.51M ops/s | 285 ns | 56 MB/s |
| Buffer string 4 KiB write+read | 409,216 ops/s | 2.44 us | 3.35 GB/s |
| Buffer string 64 KiB write+read | 26,157 ops/s | 38.23 us | 3.43 GB/s |
| Buffer hex encode 64 B | 5.50M ops/s | 182 ns | 352 MB/s |
| Buffer base64 encode 64 B | 5.80M ops/s | 172 ns | 371 MB/s |
| Codecs base64 decode 4 KiB | 312,591 ops/s | 3.20 us | 1.28 GB/s |
| Codecs base64 decode 64 KiB | 19,605 ops/s | 51.01 us | 1.28 GB/s |
| Codecs hex decode 64 KiB | 13,984 ops/s | 71.51 us | 916 MB/s |
| Codecs JSON encode array 64 KiB | 3,202 ops/s | 312.34 us | 210 MB/s |
| Codecs JSON decode array 64 KiB | 3,038 ops/s | 329.14 us | 199 MB/s |
| Codecs JSON decode object 1 KiB | 62,210 ops/s | 16.07 us | 63 MB/s |
| Codecs XML parse element+attribute | 75,371 ops/s | 13.27 us | 76 MB/s |
| Codecs CSV decode 64 rows | 25,982 ops/s | 38.49 us | 68 MB/s |
| Codecs form decode 22 fields | 398,095 ops/s | 2.51 us | 179 MB/s |
| Sodium SHA-256 1 KiB | 369,040 ops/s | 2.71 us | 378 MB/s |
| Sodium SHA-256 64 KiB | 6,387 ops/s | 156.56 us | 419 MB/s |
| Sodium HMAC-SHA256 1 KiB | 304,654 ops/s | 3.28 us | 312 MB/s |
| Sodium secretbox enc+dec 1 KiB | 329,852 ops/s | 3.03 us | 676 MB/s |
| Sodium secretbox enc+dec 64 KiB | 8,712 ops/s | 114.78 us | 1.14 GB/s |
| Sodium sign+verify 1 KiB | 11,416 ops/s | 87.60 us | 23 MB/s |
| Sodium randombytes 32 B | 6.12M ops/s | 163 ns | 196 MB/s |
| Sodium AEAD ChaCha20 enc+dec 1 KiB | 459,538 ops/s | 2.18 us | 941 MB/s |
| Sodium AEAD XChaCha20 enc+dec 1 KiB | 427,307 ops/s | 2.34 us | 875 MB/s |
| Sodium AEAD AES-256-GCM enc+dec 1 KiB | 1.28M ops/s | 779 ns | 2.63 GB/s |
| Sodium AEAD AEGIS-256 enc+dec 1 KiB | 1.46M ops/s | 686 ns | 2.99 GB/s |