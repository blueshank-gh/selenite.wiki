# Buffer

`selenite.buffer` is a growable byte array with checked reads and writes.\
The default byte order is little endian.

```text
selenite.buffer.new([capacity] [, options]) -> buffer
```

`options.endian` is `"le"` or `"be"`.\
A per-call endian option overrides the buffer default.\
`capacity` reserves the initial allocation, the buffer still grows as needed and starts with length zero.

## Writes

```text
buffer:write_u8(value) -> buffer
buffer:write_i8(value) -> buffer
buffer:write_u16(value [, options]) -> buffer
buffer:write_i16(value [, options]) -> buffer
buffer:write_u32(value [, options]) -> buffer
buffer:write_i32(value [, options]) -> buffer
buffer:write_u64(value [, options]) -> buffer
buffer:write_i64(value [, options]) -> buffer
buffer:write_f32(value [, options]) -> buffer
buffer:write_f64(value [, options]) -> buffer
buffer:write_string(value) -> buffer
buffer:write_bytes(value) -> buffer
```

- Multi-byte writes accept `{ endian = "le" }` or `{ endian = "be" }`.
- `write_string` and `write_bytes` append the string bytes with no length prefix.
- Every write returns the buffer, so writes can be chained.
- A write that would exceed the 256 MiB buffer cap returns `nil, err` with code `range_error`.

## Reads

```text
buffer:read_u8() -> number, err
buffer:read_i8() -> number, err
buffer:read_u16([options]) -> number, err
buffer:read_i16([options]) -> number, err
buffer:read_u32([options]) -> number, err
buffer:read_i32([options]) -> number, err
buffer:read_u64([options]) -> number, err
buffer:read_i64([options]) -> number, err
buffer:read_f32([options]) -> number, err
buffer:read_f64([options]) -> number, err
buffer:read_string(length) -> string, err
buffer:read_bytes(length) -> string, err
```

A read that runs past the end returns `nil, err` with code `underflow` and does not advance the position.\
`read_string` and `read_bytes` read exactly `length` bytes.\
A negative length returns `invalid_argument`.

## Position and views

```text
buffer:seek(offset [, whence]) -> integer, err
buffer:tell() -> integer
buffer:len() -> integer
buffer:remaining() -> integer
buffer:sub(i [, j]) -> string
buffer:hex() -> string
buffer:base64() -> string
buffer:tostring() -> string
```

- `whence` is `"set"`, `"cur"` (the default), or `"end"`.
- `seek` returns the new cursor position.
  - A negative target or an overflowing target returns an error.
- `tell` returns the current read position.
- `len` returns the total byte length.
- `remaining` returns the bytes left after the read position.
- `sub` returns a string slice.
- `hex` returns lowercase hex.
- `base64` returns standard base64 text.
- `tostring` returns the raw buffer contents.

## Metatable access

Numeric access is available through the metatable as well as the methods:

```lua
local buf = selenite.buffer.new()
buf[1] = 0x41
local first = buf[1]
local length = #buf
```

- `buf[i]` is 1-based.
- An out-of-range read returns `nil, err` with code `range_error`.
- A write past the end grows the buffer.
- A non-integer or out-of-range index, or a value outside 0 to 255, raises a Lua error.
- `#buf` returns the total length.

## Example

```lua
local buf = selenite.buffer.new()

buf:write_u16(0x1234, { endian = "be" })
buf:write_string("ping")
buf:seek(0)

local kind = buf:read_u16({ endian = "be" })
local body = buf:read_string(4)

assert(kind == 0x1234)
assert(body == "ping")
```

## Notes

- Buffers are for structured binary reads and writes.
  - Lua strings remain the normal representation for network payloads.
- The codec set is fixed-width integers, floats, strings, and byte strings.
- Values are encoded in the selected little-endian or big-endian byte order, no hidden length prefix is added.
- Both endian modes are supported by every multi-byte integer and float reader and writer.
- The maximum buffer size is 256 MiB.
  - Grow, seek, and encode paths use checked arithmetic and catch allocation failures.
- A short read returns `nil` plus an error table with code `underflow`.
  - Excessive size or capacity returns `range_error` or `out_of_memory`.

## See also

- [Codecs](Codecs) for hex and base64 conversion.
- [Sodium](Sodium) for raw binary keys and ciphertext.
