# SQL

`selenite.sql` provides asynchronous Postgres and MySQL/MariaDB wire-protocol clients with no native database library dependency.\
Both drivers use the existing runtime, sockets, TLS, and owner-thread callbacks.\
The Postgres driver is exposed at `selenite.sql.postgres` and the MySQL/MariaDB driver at `selenite.sql.mysql`.

- `SELENITE_ENABLE_POSTGRES` defaults to `ON`.
- `SELENITE_ENABLE_MYSQL` defaults to `ON`.
- A disabled driver subtable is absent, matching `selenite.sodium`.
- When both drivers are disabled, `selenite.sql` is absent.
- The drivers link against no new third-party library, and auth crypto is implemented in-tree.

## Sentinels and binary parameters

```text
selenite.sql.null
selenite.sql.bytes(data) -> bytes
```

- `selenite.sql.null` is a singleton userdata used for SQL NULL on both input and output.
- Passing `selenite.sql.null` in a parameter array sends NULL and keeps the parameter array dense.
- Rows never contain Lua `nil` holes because SQL NULL values are `selenite.sql.null`.
- `selenite.sql.bytes` wraps a Lua string as binary input.
  - Postgres sends it as `bytea` text input and MySQL sends it as a binary blob parameter.
- Output binary values are plain Lua strings, and Lua strings are byte-safe.

## Connect

```text
selenite.sql.postgres.connect(url [, options]) -> client, err
selenite.sql.mysql.connect(url [, options]) -> client, err
```

- Connecting is asynchronous.
  - Wait for `on_connect` and `client:is_connected()` before calling query methods.
- `close` is idempotent, and `close` on an active transaction closes the connection so the server rolls back.
- `client:status()` returns `"connecting"`, `"connected"`, or `"closed"`.
- `client:transaction_status()` returns `"idle"`, `"transaction"`, or `"failed"` from server status.

### Postgres URLs

- Schemes `postgres` and `postgresql` default to port 5432.
- URLs accept `username:password@host:port/database`, bracketed IPv6 hosts, and percent-encoded credentials.
- `sslmode` accepts `disable`, `prefer`, `require`, and `verify-full`.
  - `verify-full` maps to `ssl_mode = "require"` with `verify_tls = true`.
- `sslmode=verify-ca` and `sslmode=allow` return `nil, "invalid_argument"`.
- The `application_name` query parameter and option default to `"selenite"`.
- The database defaults to the user name when the path is empty.
- Unknown query parameters return `nil, "invalid_argument"`.

### MySQL and MariaDB URLs

- Schemes `mysql` and `mariadb` default to TLS mode `"prefer"` and port 3306.
- Schemes `mysqls` and `mariadbs` force TLS mode `"require"` and reject a conflicting `ssl_mode = "disable"`.
- The database path is optional.
  - The user name is required after URL and option merge.
- `ssl-mode` or `ssl_mode` accepts `disabled`, `preferred`, and `required` case-insensitively.
- `charset` accepts `utf8mb4` (default), `utf8`, `latin1`, and `binary`.
- Unknown query parameters return `nil, "invalid_argument"`.

### Common options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `username` | string | URL value | User name override |
| `password` | string | URL value | Password override |
| `database` | string | URL value | Database override |
| `ssl_mode` | string | `"prefer"` | `disable`, `prefer`, or `require` |
| `verify_tls` | boolean | true | Verify certificate chain and host name when TLS is used |
| `server_name` | string | host | SNI and certificate host name |
| `ca_pem` | string | nil | Inline PEM CA bundle for TLS |
| `cert_pem` | string | nil | Inline PEM client certificate chain |
| `key_pem` | string | nil | Inline PEM client private key, required with `cert_pem` |
| `multi_statements` | boolean | false | Allow multiple statements in one query |
| `connect_timeout_ms` | integer | 30000 | TCP, TLS, and auth timeout, `0` disables it |
| `command_timeout_ms` | integer | 30000 | Default per-query timeout, `0` disables it |
| `reconnect` | boolean | false | Reconnect after an unexpected post-connect drop |
| `reconnect_delay_ms` | integer | 250 | Exponential backoff base delay |
| `max_reconnect_attempts` | integer | 0 | Attempt limit, `0` means no limit |
| `reconnect_jitter_ms` | integer | 0 | Random jitter per reconnect delay |
| `max_packet_bytes` | integer | 16777216 | Maximum single protocol message or reassembled packet |
| `max_result_bytes` | integer | 67108864 | Maximum buffered bytes per query result |
| `max_rows` | integer | 100000 | Maximum rows per result set |
| `max_columns` | integer | 1024 | Maximum columns per result set |
| `on_connect` | function | nil | Called with `(self)` after handshake succeeds |
| `on_disconnect` | function | nil | Called with `(self, err)` on unexpected drop |
| `on_reconnect` | function | nil | Called with `(self)` after reconnect and handshake |
| `on_error` | function | nil | Called with `(self, err)` for async client errors |
| `on_notice` | function | nil | Called with `(self, notice)` for Postgres notices collected during a query |

- `prefer` tries TLS when the server supports it and falls back only when the server explicitly declines TLS.
- TLS handshake or verification failure returns `tls_error` and never downgrades to plaintext.
- `require` returns `tls_error` when the server declines TLS or verification fails, and `tls_unavailable` when Selenite is built without TLS.
- `prefer` without TLS build support connects in plaintext.
- TLS material with `ssl_mode = "disable"` returns `nil, "tls_config"`, and `cert_pem` without `key_pem` returns `nil, "tls_config"`.
- Client TLS material uses inline PEM strings only, and options never read files.
- Reconnect starts after one successful connection, and a failed initial connect does not retry.
- Reconnect invalidates prepared statements and transactions because session state is lost.
- Postgres startup auth supports trust, cleartext, MD5, and SCRAM-SHA-256 without channel binding.
- MySQL auth supports `mysql_native_password`, `caching_sha2_password` fast auth, and TLS-based full auth for `caching_sha2_password`, `mysql_clear_password`, and `sha256_password`.
- `caching_sha2_password` full auth and cleartext auth without TLS return `auth_requires_tls`.
- GSS, SSPI, Kerberos, `auth_socket`, `ed25519`, and old password plugins are unsupported and return `auth_error` or `unsupported`.

### Client methods

```text
client:query(sql [, params [, options]]) -> request, err
client:prepare(sql [, options]) -> statement, err
client:transaction([options]) -> transaction, err
client:escape(str) -> string, err
client:close() -> boolean
client:id() -> integer
client:driver() -> "postgres" | "mysql"
client:is_connected() -> boolean
client:status() -> "connecting" | "connected" | "closed"
client:transaction_status() -> "idle" | "transaction" | "failed"
client:info() -> table, err
```

- `query`, `prepare`, and `transaction` return `nil, "not_connected"` until connected and `nil, "closed"` after close.
- `query`, `prepare`, and `transaction` return `nil, "busy"` while a transaction owns the connection.
- `query`, `prepare`, and `transaction` return `nil, "queue_full"` when 4096 commands are already pending.
- A client accepts at most 4096 pending commands.
- `info` returns driver details after connect.
  - Postgres includes `server_version`, `server_encoding`, `client_encoding`, `application_name`, `backend_pid`, and a `parameters` table.
  - MySQL includes `server_version`, `connection_id`, `charset`, `auth_plugin`, and `capabilities`.
- `escape` returns `str` escaped for the content of a single-quoted SQL string literal.
  - It does not add the surrounding quotes.
  - It escapes values only and never identifiers, table names, or SQL keywords.
  - Non-string values, Postgres NUL bytes, and input larger than 64 MiB return `nil, "invalid_argument"`.
  - Calling it before connect returns `nil, "not_connected"` and after close returns `nil, "closed"`.
  - Prefer parameters or prepared statements. Use `escape` only for raw SQL string literals.
  - Postgres doubles single quotes and doubles backslashes when `standard_conforming_strings` is off.
  - Postgres returns `nil, "unsupported"` when `client_encoding` is not UTF8.
  - MySQL escapes backslash sequences, quotes, NUL, newline, carriage return, and Ctrl-Z when backslash escapes are enabled.
  - MySQL doubles single quotes only when `NO_BACKSLASH_ESCAPES` is active in server status flags.

## Queries

```lua
local params = { 42, selenite.sql.null, selenite.sql.bytes("\0\1") }
local request = client:query("SELECT id, name, body FROM items WHERE id = $1", params, { row_mode = "array" })
local result, err = selenite.util.await(function()
    return request:await()
end, 5.0)
```

- SQL must be a string no larger than 64 MiB.
  - Other values return `nil, "invalid_argument"`.
- Parameters are passed as a dense array of strings, numbers, booleans, `selenite.sql.null`, or `selenite.sql.bytes` values.
- A table with only string keys is treated as options, a dense array table is treated as parameters, and a mixed table or scalar parameter returns `nil, "invalid_argument"`.
- Parameter values are never interpolated into SQL text.
- Postgres placeholders use `$1`, `$2`, and so on.
  - MySQL placeholders use `?`.
- Parameterized queries always use the extended or prepared path and are single statements.
- With `multi_statements = false`, multiple SQL statements are rejected by the server path.
- With `multi_statements = true`, a parameterless Postgres query uses the simple query protocol and a MySQL client negotiates `CLIENT_MULTI_STATEMENTS`.
- A multi-statement query that returns more than one result returns an array of result tables in statement order.
- A transaction or statement handle keeps its own command ordering on the connection.
  - The connection does not pipeline commands.

### Query options

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `timeout_ms` | integer | `command_timeout_ms` | Per-query timeout, `0` disables it |
| `on_response` | function | nil | Called with `(result)` when the query completes |
| `on_error` | function | nil | Called with `(err)` when the query fails |
| `row_mode` | string | `"named"` | `"named"` row tables or `"array"` row tables |
| `decode` | boolean | true | Decode values by column type, false returns raw strings |
| `max_rows` | integer | client value | Per-query row cap, must be positive |
| `max_result_bytes` | integer | client value | Per-query result byte cap, must be positive |

- `on_response` and `on_error` callbacks run only on the owner thread inside `selenite.runtime()`.
- A query timeout settles the request with `timeout` and closes the connection so later replies stay aligned.
- A cancelled request stops waiting, while an already-sent reply is drained to keep the connection aligned.
- An unreceived queued request marked cancelled may be skipped without sending.

### Request methods

```text
request:await() -> result, err
request:on_response(fn) -> request
request:on_error(fn) -> request
request:cancel() -> boolean
request:close() -> boolean
request:id() -> integer
```

- `await` yields a continuation for `selenite.util.await` or a coroutine task.
- Passing `nil` or `false` to `on_response` or `on_error` clears the callback.
- `close` is an alias for `cancel`.
- `cancel` returns `true` when the request was pending and `false` when it already completed or was closed.

### Callback style

Callbacks are an alternative to `await`.

```lua
client:query("SELECT id FROM users WHERE id = $1", { 42 }, {
    on_response = function(result)
        print(result[1].id)
    end,
    on_error = function(err)
        print(err.code, err.message)
    end,
})
```

- Callbacks run on the owner thread inside `selenite.runtime()`.
- A request created with callbacks stays registered until it settles, so its return value can be ignored.
- `request:on_response` and `request:on_error` set the same callbacks after the request is created.
- Calling `await` on a handle replaces its registered callbacks.
- `client:prepare`, `client:transaction`, `tx:commit`, and `tx:rollback` accept `on_response` and `on_error` in their options.
- Prepare and transaction begin callbacks receive `true` on success.
- Query, execute, commit, and rollback callbacks receive the result table.

## Prepared statements

```lua
local statement = client:prepare("SELECT id, name FROM users WHERE id = $1")
local result, err = selenite.util.await(function()
    return statement:execute({ 42 }):await()
end, 5.0)
statement:close()
```

```text
statement:await() -> true, err
statement:on_response(fn) -> statement
statement:on_error(fn) -> statement
statement:execute([params [, options]]) -> request, err
statement:close() -> boolean
statement:id() -> integer
statement:param_count() -> integer
statement:column_count() -> integer
statement:sql() -> string
```

- `prepare` validates SQL, queues the server-side prepare, and returns a statement handle immediately.
- `statement:await()` waits for prepare completion and returns `true` or `nil, err`.
- `statement:on_response` and `statement:on_error` register prepare completion callbacks as an alternative to `statement:await()`.
- `client:prepare` accepts `on_response` and `on_error` in its options table for the same prepare completion callbacks.
- `statement:execute` called before prepare completion queues behind the prepare.
- If prepare fails, queued executes fail with the prepare error and are never sent.
- Parameter count is validated once prepare metadata is available, and a mismatch returns `nil, "invalid_argument"`.
- `statement:close` rejects future and queued unsent executes with `closed`, lets an in-flight execute finish, and frees the server-side statement after it.
- Statements are connection-scoped.
  - They are invalidated by connection loss and reconnect and are never transparently re-prepared.
- Postgres `client:query` without a statement handle uses an unnamed extended query.
  - MySQL uses an unnamed prepare and execute pair and closes it after the result.

## Transactions

```lua
local tx = client:transaction()
local result, err = selenite.util.await(function()
    local debit, debit_err = tx:query(
        "UPDATE accounts SET balance = balance - $1 WHERE id = $2",
        { 25, 42 }
    ):await()
    if not debit then
        return nil, debit_err
    end
    local credit, credit_err = tx:query(
        "UPDATE accounts SET balance = balance + $1 WHERE id = $2",
        { 25, 7 }
    ):await()
    if not credit then
        return nil, credit_err
    end
    return tx:commit():await()
end, 5.0)

if not result then
    selenite.util.await(function()
        return tx:rollback():await()
    end, 5.0)
end
```

```text
transaction:query(sql [, params [, options]]) -> request, err
transaction:commit([options]) -> request, err
transaction:rollback([options]) -> request, err
transaction:await() -> true, err
transaction:on_response(fn) -> transaction
transaction:on_error(fn) -> transaction
transaction:close() -> boolean
transaction:status() -> "starting" | "active" | "failed" | "ending" | "closed"
transaction:is_active() -> boolean
transaction:id() -> integer
```

- `transaction` queues `BEGIN` or `START TRANSACTION` and returns a handle immediately.
- The client is busy until commit or rollback completes, the transaction fails to begin, or the connection fails.
- `tx:query` queues behind `BEGIN`, so callers do not need to await begin before queueing queries.
- `tx:await()` waits for begin completion and returns `true` or `nil, err`.
- `transaction:on_response` and `transaction:on_error` register begin completion callbacks as an alternative to `tx:await()`.
- `client:transaction` accepts `on_response` and `on_error` in its options table for the same begin completion callbacks.
- `tx:commit` and `tx:rollback` accept `on_response` and `on_error` in their options table for request completion.
- If begin fails, queued transaction requests fail with the same error and the client becomes free.
- `commit` and `rollback` return awaitable requests.
  - A second end call returns `nil, "closed"`.
- In Postgres, a statement error inside a transaction leaves the transaction in failed state until rollback.
  - `tx:status()` and `client:transaction_status()` expose this.
- `close` rolls back an active transaction and returns `true` when it initiated rollback, `false` otherwise.
- Garbage collection queues rollback for an active transaction when possible, but callers should close explicitly.
- Running `BEGIN` or `START TRANSACTION` manually through `query` is allowed but bypasses transaction handle exclusivity.

## Result shape

```lua
result = {
    { id = 1, name = "Ada" },
}
result.columns = {
    { name = "id", type = "int4", type_id = 23, format = "text" },
    { name = "name", type = "text", type_id = 25, format = "text" },
}
result.row_count = 1
result.command = "SELECT 1"
result.transaction_status = "idle"
```

- A result is an array of row tables.
  - `#result` and `ipairs` iterate rows only.
  - Named rows are default, and `row_mode = "array"` returns dense arrays in column order.
- Result metadata lives in a metatable `__index` table, not in the hash part of the result.
  - `result.columns`, `result.row_count`, `result.command`, `result.affected_rows`, `result.last_insert_id`, `result.transaction_status`, and `result.notices` read normally.
  - `pairs(result)`, `next(result)`, `rawget`, and JSON encoders see only the row array.
- Duplicate column names overwrite in named mode.
  - Array mode preserves every column.
- SQL NULL values are `selenite.sql.null` in both row modes.
- `columns` always has metadata for each result column.
  - Postgres entries include `name`, `type`, `type_id`, `format`, `table_id`, and `column_id`.
  - MySQL entries include `name`, `type`, `type_id`, `format`, `table`, `schema`, `unsigned`, `binary`, `decimals`, and `length`.
- `row_count` is the number of rows returned and equals `#result`.
- `affected_rows` is present for DML and commands where the server reports a count.
- `last_insert_id` is present on MySQL OK packets when nonzero.
- `command` is the Postgres command tag or a MySQL synthesized command label.
- `transaction_status` is attached from server status where available.
- `notices` is present when notices were collected during the query.
- A statement without rows returns an empty result array with its metadata.
- A multi-statement query returns an array of result tables, one per statement.
  - Each entry has its own rows and metadata.

### Type mapping

| SQL value | Lua value |
| --- | --- |
| NULL | `selenite.sql.null` |
| Postgres boolean | boolean |
| Integers within +/-9007199254740992 | number |
| Larger integers | decimal string |
| Postgres numeric and money | exact decimal string |
| MySQL decimal | exact decimal string |
| Float and double | number, including NaN and infinity where the runtime supports them |
| Text, varchar, char, uuid, date, time, timestamp, interval, inet, json, jsonb | string |
| Postgres bytea | raw bytes Lua string |
| MySQL binary, blob, bit, geometry | raw bytes Lua string |
| MySQL tinyint(1) | number, not guessed as boolean |
| Postgres arrays and composites | server text representation as string |

- `decode = false` returns every non-null value as a raw string.
- JSON and JSONB remain strings.
  - Decode them explicitly with `selenite.codecs.json.decode`.
- MySQL text results decode from column metadata.
  - MySQL prepared results decode from the binary row format.
- Postgres uses text result format in this version and decodes common type OIDs by name.

## Errors

Immediate failures return `nil, "code"`. Asynchronous failures are tables with `code`, `message`, `module = "sql"`, `driver`, `handle`, and applicable vendor fields.

```lua
err = {
    code = "sql_error",
    message = "duplicate key value violates unique constraint",
    module = "sql",
    driver = "postgres",
    handle = 12,
    sqlstate = "23505",
    detail = "...",
    constraint = "users_email_key",
    table = "users",
}
```

| Code | Meaning |
| --- | --- |
| `invalid_argument` | Bad URL, option, SQL argument, parameter, or parameter count |
| `not_connected` | Operation before connect completes |
| `closed` | Client, request, statement, or transaction handle is closed |
| `busy` | Connection is owned by an active transaction or begin request |
| `queue_full` | Pending command limit reached |
| `tls_unavailable`, `tls_config`, `tls_error` | TLS support, option, or handshake failure |
| `dns_error`, `connect_error` | Host resolution or TCP connect failure |
| `auth_error` | Authentication failed or server rejected credentials |
| `auth_requires_tls` | Full caching_sha2 or cleartext auth requires TLS in this version |
| `sql_error` | Server rejected the statement |
| `protocol_error` | Malformed, oversized, or unsupported protocol frame or result limit |
| `connection_closed` | Connection dropped, pending work failed |
| `timeout` | Connect, prepare, or query timeout, connection closed |
| `reconnect_exhausted` | Reconnect attempts exhausted |
| `unsupported` | Unsupported auth plugin, protocol feature, Postgres client encoding for escape, or LOCAL INFILE request |
| `internal`, `no runtime` | Runtime or internal failure |

Postgres errors include `sqlstate`, `severity`, `detail`, `hint`, `position`, `where`, `schema`, `table`, `column`, `data_type`, and `constraint` when the server sends them.
MySQL errors include `errno`, `sqlstate`, and `detail` when the server sends them.

## Limits and security

- `max_packet_bytes` caps a single Postgres message or reassembled MySQL packet and rejects larger frames with `protocol_error`.
- `max_result_bytes` caps buffered row data per query result.
- `max_rows` and `max_columns` cap result set shape before large allocations.
- SQL text larger than 64 MiB returns `nil, "invalid_argument"`.
- Parameter count is capped at 65535.
- MySQL `LOCAL INFILE` requests are rejected with `unsupported` and close the connection.
- Server error messages and connection failures never include the password.
- TLS verification defaults to true, uses `ca_pem` when provided or the system trust store otherwise, and `verify_tls = false` disables chain and host name verification.
- MySQL non-TLS RSA public key exchange, Postgres channel binding, Postgres server-side cancel requests, streaming results, COPY, LISTEN/NOTIFY, stored procedure output parameters, Unix domain sockets, and ORM, pooling, schema, or migration layers are not implemented.

## Threading and lifecycle

- Callbacks run only on the owner thread inside `selenite.runtime()`, never before the next call.
- Socket reads, framing, auth, and state changes run on the bound IO context.
- A connection executes commands serially on the wire.
  - A connection does not pipeline queries.
- Request timeout closes the connection to keep protocol state aligned before reconnect.
- `request:cancel()` stops waiting and drains an already-sent reply, keeping the connection usable.
- Statements and transactions fail with `connection_closed` on drop and are never transparently restarted.
- `close` stops the client, fails pending work, releases callbacks on the owner thread, and clears passwords where practical.

## Complete example

```lua
local client = selenite.sql.postgres.connect("postgres://app:secret@127.0.0.1:5432/appdb?sslmode=prefer", {
    reconnect = false,
    on_disconnect = function(self, err)
        print("postgres dropped", err.code, err.message)
    end,
})

local deadline = selenite.util.now() + 5.0
while not client:is_connected() and selenite.util.now() < deadline do
    selenite.runtime()
    selenite.util.sleep(0.01)
end
assert(client:is_connected(), "postgres did not connect")

local profile, profile_err = selenite.util.await(function()
    return client:query(
        "SELECT id, name, deleted_at FROM users WHERE id = $1",
        { 42 }
    ):await()
end, 5.0)
assert(profile, profile_err and profile_err.message)

for _, row in ipairs(profile) do
    if row.deleted_at == selenite.sql.null then
        print(row.id, row.name, "active")
    end
end

local inserted, insert_err = selenite.util.await(function()
    return client:query(
        "INSERT INTO uploads (owner_id, body) VALUES ($1, $2) RETURNING id",
        { 42, selenite.sql.bytes("\0\1\2") }
    ):await()
end, 5.0)
assert(inserted, insert_err and insert_err.message)

client:close()
```

MySQL example:

```lua
local client = selenite.sql.mysql.connect("mysqls://app:secret@127.0.0.1:3306/appdb?charset=utf8mb4", {
    ssl_mode = "require",
    verify_tls = true,
})
```

## Integration testing against real servers

The default CTest suite uses Lua protocol mock servers so it runs without database services.\
Real-server checks run with `SELENITE_TEST_POSTGRES_URL` and `SELENITE_TEST_MYSQL_URL` set to valid connection URLs and the matching scripts under `tests/integration/`.

```powershell
$env:SELENITE_TEST_POSTGRES_URL = "postgres://user:pass@127.0.0.1:5432/appdb?sslmode=prefer"
$env:SELENITE_TEST_MYSQL_URL = "mysql://user:pass@127.0.0.1:3306/appdb?ssl-mode=preferred"
build/windows-x64/bin/Release/selenite_e2e_host.exe --lua test-runtimes/luajit/lua51.dll --module build/windows-x64/bin/Release/selenite_vjit_win64.dll --script tests/integration/postgres.lua
build/windows-x64/bin/Release/selenite_e2e_host.exe --lua test-runtimes/luajit/lua51.dll --module build/windows-x64/bin/Release/selenite_vjit_win64.dll --script tests/integration/mysql.lua
```

- Without the environment variables the scripts print `SKIP` and succeed so they are safe to run in any shell.

## See also

- [Redis](Redis) for the async request and reconnect pattern.
- [Getting Started](Getting-Started) for build options.
- [Runtime](Runtime) for callback and close rules.
- [Buffer](Buffer) for binary value handling.
- [Codecs](Codecs) for JSON decoding.
