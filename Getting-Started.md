# Getting Started

## Requirements

- Windows 10 or 11 on x86 or x64, or Linux on x86, x64, ARM, or AArch64.
- CMake 3.25 or newer.
- A C++20 compiler: MSVC 2022, GCC 12 or newer, or Clang 15 or newer.
- A host process that supplies Lua 5.1, 5.2, 5.3, 5.4, 5.5, or LuaJIT 2.1.
- libcurl for the HTTP and RPC clients, built with HTTP/2 support for HTTP/2 negotiation.
- OpenSSL for TLS, libsodium for `selenite.sodium`, zlib for HTTP and WebSocket compression, and nghttp2 for the HTTP/2 server are optional dependencies.
  - All enable by default where applicable and auto-disable with a warning when not found.
  - HTTP/2 requires TLS plus nghttp2, and auto-disables with a warning when either is unavailable.
  - HTTP/3 requires a QUIC-capable TLS backend such as OpenSSL 3.5.0 or newer, ngtcp2, and nghttp3, and disables by default with `SELENITE_ENABLE_HTTP3=OFF`.
- No Lua runtime is bundled, and the host provides the Lua binary or exports the Lua C API.

The DynSOL submodule ships the Lua headers, and the module resolves host Lua symbols at load time through DynSOL.

## Build with CMake presets

Configure the platform preset, then build the configuration preset.\
Initialize the DynSOL submodule first:

```powershell
git submodule update --init --recursive
```

Windows x64:

```powershell
cmake --preset windows-x64
cmake --build --preset release --parallel
```

Linux x64:

```bash
cmake --preset linux-x64
cmake --build --preset linux-x64-release --parallel
```

Linux x86:

```bash
cmake --preset linux-x86
cmake --build --preset linux-x86-release --parallel
```

Linux AArch64:

```bash
cmake --preset linux-arm64
cmake --build --preset linux-arm64-release --parallel
```

Linux ARM 32-bit:

```bash
cmake --preset linux-arm
cmake --build --preset linux-arm-release --parallel
```

AArch64 Linux builds are tested and packaged in CI under `linux/arm64`.\
32-bit ARM Linux builds are tested and packaged in CI under `linux/arm`.\
Cross-compile ARM 32-bit on another Linux host with `-DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/linux-arm.cmake`.\
When `qemu-arm-static` or `qemu-arm` is on `PATH` and `/usr/arm-linux-gnueabihf` exists, the toolchain uses it as the CTest emulator.

### Configure presets

| Preset | Host | Architecture | Generator |
| --- | --- | --- | --- |
| `windows-x64` | Windows 10 or 11 | x64 | Visual Studio 17 2022 |
| `windows-x86` | Windows 10 or 11 | x86 | Visual Studio 17 2022, Win32 |
| `linux-x64` | Linux | x64 | Ninja |
| `linux-x86` | Linux | x86 | Ninja, -m32 |
| `linux-arm64` | Linux | AArch64 | Ninja |
| `linux-arm` | Linux | ARM 32-bit | Ninja |

### Build presets

| Preset | Configuration | Output |
| --- | --- | --- |
| `release` | Release | `build/windows-x64/bin/Release/` |
| `debug` | Debug | `build/windows-x64/bin/Debug/` |
| `windows-x86-release` | Release | `build/windows-x86/bin/Release/` |
| `windows-x86-debug` | Debug | `build/windows-x86/bin/Debug/` |
| `linux-x64-release` | Release | `build/linux-x64/bin/Release/` |
| `linux-x86-release` | Release | `build/linux-x86/bin/Release/` |
| `linux-arm64-release` | Release | `build/linux-arm64/bin/Release/` |
| `linux-arm-release` | Release | `build/linux-arm/bin/Release/` |

Run the matching configure preset before a build preset.\
`--parallel` builds with all available cores, and a number such as `--parallel 8` caps the job count on a shared machine:

```powershell
cmake --build --preset release --parallel 8
```

## Build artifacts

The build produces one shared library per Lua target:

```text
selenite_v51_<arch>
selenite_v52_<arch>
selenite_v53_<arch>
selenite_v54_<arch>
selenite_v55_<arch>
selenite_vjit_<arch>
```

Windows uses the `win64` or `win86` suffix and a `.dll`, and Linux uses `linux64`, `linux86`, `linuxarm64`, or `linuxarm` and a `.so`.\
Examples:

```text
build/windows-x64/bin/Release/selenite_v55_win64.dll
build/linux-x64/bin/Release/selenite_v55_linux64.so
build/linux-x86/bin/Release/selenite_v55_linux86.so
build/linux-arm64/bin/Release/selenite_v55_linuxarm64.so
build/linux-arm/bin/Release/selenite_v55_linuxarm.so
```

## Loading the module

The exported entry point is `luaopen_selenite`:

```lua
local selenite = require("selenite")
```

- The artifact name contains the Lua target, so the host must make it resolvable as `selenite` by renaming or copying it, or by adding its directory and name to `package.cpath`.
- A host that loads the library directly also gets a global `selenite` table.
- Garry's Mod loads the same module through its `gmod13_open` entry point on x86 and x64 Windows and Linux, where the DLL file name is arbitrary, so a `selenite.dll`-style name is fine.

## Static dependencies

- `SELENITE_STATIC_DEPS` defaults to `ON`, preferring static OpenSSL, and static libsodium, libcurl, zlib, nghttp2, ngtcp2, nghttp3, and libdatachannel when `SELENITE_SODIUM_ROOT`, `SELENITE_CURL_ROOT`, `SELENITE_ZLIB_ROOT`, `SELENITE_NGHTTP2_ROOT`, `SELENITE_NGTCP2_ROOT`, `SELENITE_NGHTTP3_ROOT`, or `SELENITE_RTC_ROOT` points at a static prefix.
- CI and release builds use vcpkg static triplets, so the module loads without libcurl, libnghttp2, libsodium, zlib, OpenSSL, or libdatachannel on the host.
- `SELENITE_STATIC_STDLIB` defaults to `ON` on GNU Linux and links libstdc++ and libgcc statically, leaving the C runtime and system libraries dynamic.
- Static archives must use position-independent code.
  - Ubuntu's packaged `libsodium.a` does not, so use a vcpkg prefix or build with `--disable-pie CFLAGS=-fPIC`.
- Set `-DSELENITE_STATIC_DEPS=OFF` to allow shared dependencies.
- `SELENITE_CURL_ROOT` points at a libcurl prefix, for example a vcpkg static triplet root with `curl[core,http2]`.

## TLS

TLS is chosen at runtime from the URL scheme:

- `http` and `ws` stay plaintext.
- `https` and `wss` require TLS, and so do raw TCP with `options.tls = true`, `mqtts://`, `tls://` for NATS, `rediss://` or `valkeys://` for Redis, and SQL URLs with `sslmode=require`, `ssl-mode=required`, or `mysqls://` and `mariadbs://` schemes.
- SQL `postgres://` and `mysql://` URLs default to `ssl_mode = "prefer"` and fall back only when the server declines TLS.

`SELENITE_ENABLE_TLS` defaults to `ON`:

- Configure runs `find_package(OpenSSL QUIET)`, and missing OpenSSL disables TLS with a warning.
- Without TLS, a TLS scheme returns `nil, "tls_unavailable"` before connecting and never downgrades to plaintext.
- Server TLS uses `tls = true` plus inline `cert_pem` and `key_pem`, and a bad PEM returns `tls_config` or `tls_error`.
- WebSocket clients accept `verify_tls`, `server_name`, `ca_pem`, `cert_pem`, and `key_pem` for `wss`.

Build without TLS explicitly:

```bash
cmake --preset linux-x64 -DSELENITE_ENABLE_TLS=OFF
cmake --build --preset linux-x64-release --parallel
```

On Windows with the preset:

```powershell
cmake --preset windows-x64 -DSELENITE_ENABLE_TLS=OFF
cmake --build --preset release --parallel
```

## HTTP/2 and HTTP/3

`SELENITE_ENABLE_HTTP2` defaults to `ON` and needs TLS and nghttp2:

- Configure searches for `nghttp2/nghttp2.h` and the `nghttp2` library, and `SELENITE_NGHTTP2_ROOT` can point at a prefix such as a vcpkg static triplet root.
- Missing TLS or nghttp2 disables HTTP/2 with a warning, and `SELENITE_REQUIRE_HTTP2=ON` makes that a configure error.
- TLS listeners advertise ALPN `h2` and `http/1.1`, set `http2 = false` on `selenite.http.serve` to stay HTTP/1.1 only, and plaintext listeners remain HTTP/1.1 only with no h2c.

`SELENITE_ENABLE_HTTP3` defaults to `OFF`:

- Enabling it needs a QUIC-capable TLS backend, ngtcp2, and nghttp3, and `SELENITE_NGTCP2_ROOT` and `SELENITE_NGHTTP3_ROOT` point at their prefixes.
- OpenSSL 3.4 lacks the required QUIC interfaces, so HTTP/3 auto-disables with a warning unless `SELENITE_REQUIRE_HTTP3=ON`.
- When unavailable, `http3 = true` returns `nil, "http3_unavailable"` and no `Alt-Svc` header is emitted.

See [HTTP](HTTP) for HTTP/2 flow control, limits, GOAWAY shutdown, and compression options.

## Sodium

`selenite.sodium` is backed by libsodium and defaults to `ON`:

- Configure searches for `sodium.h` and the `sodium` library, and `SELENITE_SODIUM_ROOT` can point at a prefix such as a vcpkg static triplet root.
- Missing libsodium disables the module with a warning, and `selenite.sodium` is absent rather than a call-time stub.
- `selenite.http.sessions` returns `nil, "sodium_unavailable"` when libsodium is disabled.

Disable it explicitly:

```bash
cmake --preset linux-x64 -DSELENITE_ENABLE_SODIUM=OFF
cmake --build --preset linux-x64-release --parallel
```

## SQL drivers

`selenite.sql` provides Postgres and MySQL/MariaDB wire-protocol clients with no native database library dependency.

- `SELENITE_ENABLE_POSTGRES` defaults to `ON` and controls `selenite.sql.postgres`.
- `SELENITE_ENABLE_MYSQL` defaults to `ON` and controls `selenite.sql.mysql`.
- A disabled driver subtable is absent, and `selenite.sql` is absent when both drivers are disabled.
- TLS support follows `SELENITE_ENABLE_TLS`. SQL still builds without TLS, and TLS-required modes return `tls_unavailable`.
- Auth crypto (MD5, SHA-1, SHA-256, HMAC, PBKDF2, and base64) is internal, so no OpenSSL Crypto or other library is needed when TLS is disabled.

Disable a driver explicitly:

```powershell
cmake --preset windows-x64 -DSELENITE_ENABLE_POSTGRES=OFF -DSELENITE_ENABLE_MYSQL=OFF
cmake --build --preset release --parallel
```

See [SQL](SQL) for URLs, auth modes, options, and the Lua API.

## Compression

`SELENITE_ENABLE_ZLIB` defaults to `ON` and controls HTTP and WebSocket compression support:

- Configure searches for `zlib.h` and the `zlib` library, and `SELENITE_ZLIB_ROOT` can point at a prefix such as a vcpkg static triplet root.
- Missing zlib disables compression support with a warning, and `SELENITE_REQUIRE_ZLIB=ON` makes that a configure error.
- The module compiles with `SELENITE_ENABLE_ZLIB=1` when zlib is linked and `0` otherwise.
- The build flag controls request `gzip` and `deflate` decoding, response compression, and WebSocket `permessage-deflate`.
  - The HTTP and WebSocket `compression` options default to `false` and must be enabled per server and per WebSocket connection.
  - Without zlib, `compression = true` leaves HTTP responses and WebSocket connections uncompressed and non-identity HTTP request encodings return `415`.

Disable it explicitly:

```bash
cmake --preset linux-x64 -DSELENITE_ENABLE_ZLIB=OFF
cmake --build --preset linux-x64-release --parallel
```

On Windows with the preset:

```powershell
cmake --preset windows-x64 -DSELENITE_ENABLE_ZLIB=OFF
cmake --build --preset release --parallel
```

## MSVC runtime

`SELENITE_MSVC_STATIC_RUNTIME` defaults to `ON` and links the MSVC runtime statically (`/MT`).\
Keep it on when the host uses the static CRT, mixing CRTs across the module boundary is unsafe.\
Turn it off when the host uses the dynamic CRT:

```powershell
cmake --preset windows-x64 -DSELENITE_MSVC_STATIC_RUNTIME=OFF
```

## Testing

`BUILD_TESTING` is on by default through `include(CTest)`, configure with tests enabled.

Run the tests with the matching preset:

```powershell
ctest --preset release
ctest --preset debug
ctest --preset windows-x86-release
```

```bash
ctest --preset linux-x64-release
ctest --preset linux-arm64-release
```

AArch64 Linux builds run the test suite in CI.\
32-bit ARM Linux builds run the full test suite in CI on AArch64 runners with native 32-bit ARM compatibility.

Set `SELENITE_TEST_LUA` to a Lua shared library so the DynSOL resolution test and the end-to-end scripts have a host runtime:

```powershell
cmake --preset windows-x64 -DSELENITE_TEST_LUA=C:/path/to/lua55.dll
```

- The test build also looks for bundled LuaJIT at `test-runtimes/luajit/lua51.dll` on Windows, then falls back to a system Lua by name.
  - Create that directory and copy a LuaJIT runtime there to run the suite without a system Lua.
- Disable tests with `-DBUILD_TESTING=OFF`.

## Examples

`examples/` contains `http_server.lua` with a fallback handler and route, `http_client.lua` driven by `selenite.runtime()`, `ws_echo.lua` for WebSocket server and client echo, and `raw_tcp_echo.lua` for TCP echo.\
Each example assumes the host opened the module and set the global `selenite` table, so a `require` host adds `local selenite = require("selenite")` at the top.

## See also

- [Runtime](Runtime) for the pump and queue model.
- [HTTP](HTTP) and [WebSocket](WebSocket) for the two highest-level transports.
- [Raw](Raw) for direct TCP and UDP.
