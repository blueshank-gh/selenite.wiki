# Codecs

`selenite.codecs` provides JSON, XML, hex, and base64 helpers.\
JSON and XML live here rather than under `selenite.util`.

All codec functions are synchronous and run on the owner thread.\
Failures return `nil` plus an error table with `module = "codecs"`.

## JSON

```text
selenite.codecs.json.encode(value [, options]) -> string, err
selenite.codecs.json.decode(string [, options]) -> value, err
```

### Encode options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `pretty` | boolean | false | Indent the output with two spaces |
| `sort_keys` | boolean | true | Sort object keys before writing |

- Lua tables encode as JSON arrays when they have contiguous integer keys `1..n`, and as JSON objects otherwise.
- An empty table encodes as an empty object.
- Object keys must be strings, a non-string key returns `invalid_argument`.
- Encoding is depth-limited to 128.
- Encode failures use `invalid_argument` or `json_error`.

### Decode options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `depth_limit` | integer | 128 | Maximum nesting depth, `max_depth` is accepted as an alias |
| `max_input_bytes` | integer | 8388608 | Reject larger input with `json_error` |

- The input is capped at 8 MiB by default.
- The depth limit applies to both the input scan and conversion to Lua.
- Decode failures use `json_error`, including size and depth violations.
- The vendored nlohmann/json parser is iterative, so deeply nested input does not recurse on the C++ stack.

```lua
local text = selenite.codecs.json.encode({
    ok = true,
    items = { 1, 2, 3 },
}, { pretty = true, sort_keys = true })

local value, err = selenite.codecs.json.decode(text, { max_input_bytes = 1048576 })
```

## XML

```text
selenite.codecs.xml.parse(string) -> table, err
selenite.codecs.xml.encode(table) -> string, err
```

`parse` returns a node table:

| Field | Type | Meaning |
| --- | --- | --- |
| `name` | string | Element name |
| `attributes` | table | Attribute name to string value |
| `text` | string | Decoded text content |
| `children` | table | Array of child node tables |

`encode` accepts the same shape.\
The `name` field is required.\
Unknown fields are ignored.

The parser is deliberately small and safe:

- Input is capped at 8 MiB.
- Nesting depth is capped at 128.
- `DOCTYPE` and custom entity declarations are rejected.
- Only `amp`, `lt`, `gt`, `quot`, and `apos` entities are decoded.
- Numeric character references are not supported.
- CDATA text is supported.
- There is no external entity, external DTD, file, or network fetch path, so XXE is not reachable.

```lua
local root = selenite.codecs.xml.parse("<root id='1'><item>hello</item></root>")
print(root.name, root.attributes.id, root.children[1].text)
```

Parse failures use `xml_error`.\
Encode failures use `invalid_argument` or `xml_error`.

## Hex

```text
selenite.codecs.hex.encode(binary) -> string, err
selenite.codecs.hex.decode(hex) -> binary, err
```

- `encode` produces lowercase hex.
- `decode` accepts lowercase or uppercase hex.
- An odd length or invalid character returns `invalid_argument`.

```lua
local text = selenite.codecs.hex.encode("\0\255")
local bytes = selenite.codecs.hex.decode(text)
```

## Base64

```text
selenite.codecs.base64.encode(binary) -> string, err
selenite.codecs.base64.decode(text) -> binary, err
selenite.codecs.base64.xencode(hex) -> base64, err
selenite.codecs.base64.xdecode(base64) -> hex, err
```

- `encode` and `decode` convert between raw bytes and standard base64 text.
- `xencode` converts hex text to base64.
- `xdecode` converts base64 text to hex.
- Invalid input returns `invalid_argument`.

```lua
local text = selenite.codecs.base64.encode("hello")
local value = selenite.codecs.base64.decode(text)
```

## Errors

| Code | Meaning |
| --- | --- |
| `invalid_argument` | Bad Lua value, size, hex, or base64 input |
| `json_error` | JSON encode or decode failed, including input size or depth |
| `xml_error` | XML parse or encode failed |

## See also

- [Buffer](Buffer) for structured binary reads and writes.
- [Sodium](Sodium) for raw binary crypto values.
