# Codecs

`selenite.codecs` provides JSON, XML, CSV, HTML escaping, form encoding, hex, and base64 helpers.\
Data formats and escaping helpers live here rather than under `selenite.util`.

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

## CSV

```text
selenite.codecs.csv.encode(rows [, options]) -> string, err
selenite.codecs.csv.decode(text [, options]) -> table, err
```

`encode` accepts an array of rows.\
Without `header`, each row is an array of strings.\
With `header`, rows are arrays or tables keyed by header name, and missing values become empty strings.
Output uses CRLF record endings and quotes fields containing delimiters, quotes, or newlines.

### Encode options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `delimiter` | string | `","` | Single-character field separator |
| `header` | table | none | Array of column names to prepend and use for header-keyed rows |

### Decode options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `delimiter` | string | `","` | Single-character field separator |
| `header` | boolean | false | Map rows by the first row instead of returning arrays |

- Delimiters cannot be a quote or newline.
- All cells remain strings and are not converted to numbers or booleans.
- Decoding with `header = true` rejects empty or duplicate header names and fills missing cells with `""`.
- Encoding with `header` rejects unknown header keys and extra columns.
- CSV input and output are capped at 100000 rows and 1024 columns.
- CSV decode input is capped at 8 MiB and encode output is capped at 64 MiB.
- Parse failures use `csv_error` and encode failures use `invalid_argument`.

```lua
local text = selenite.codecs.csv.encode({ { "name", "age" }, { "Ada", "36" } })
local rows = selenite.codecs.csv.decode(text, { header = true })
```

## HTML

```text
selenite.codecs.html.escape(value) -> string, err
```

- Escapes `&`, `<`, `>`, `"`, and `'` for HTML text and quoted attribute values.
- Input is capped at 8 MiB.
- Non-string or oversized input returns `invalid_argument`.
- The helper escapes values and does not sanitize HTML.

```lua
local value = selenite.codecs.html.escape('<a href="x">x</a>')
```

## Form

```text
selenite.codecs.form.encode(fields) -> string, err
selenite.codecs.form.decode(text) -> table, err
```

- `encode` accepts a table of string keys and string values, sorts keys, uses `+` for spaces, and percent-encodes reserved bytes.
- `decode` returns a table of string values, maps `+` to space, skips empty pairs, uses the last value for duplicate keys, and accepts an empty key.
- Both helpers use the same form-body rules as `req:form()`.
- Malformed percent escapes return `invalid_form`.
- Non-table fields and non-string keys or values return `invalid_argument`.

```lua
local body = selenite.codecs.form.encode({ name = "Ada Lovelace" })
local fields = selenite.codecs.form.decode(body)
```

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
| `invalid_argument` | Bad Lua value, option, or input rejected by a helper |
| `json_error` | JSON encode or decode failed, including input size or depth |
| `xml_error` | XML parse or encode failed |
| `csv_error` | CSV parse failed, including input size, row, column, or header errors |
| `invalid_form` | Form input contains a malformed percent escape |

## See also

- [Buffer](Buffer) for structured binary reads and writes.
- [Sodium](Sodium) for raw binary crypto values.
