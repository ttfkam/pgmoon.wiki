* [Object Model](#object-model)
* [Data Types](#data-types)

# Object Model

## Functions in Lua table returned by `require("pgmoon")`:

| function | description
| --- | ---
| [`new(options={})`](#newoptions) | Creates a new `Postgres` object. Does not connect automatically. |

## Methods on the `Postgres` object returned by `new`:

| method | description
| --- | ---
| [`postgres:connect()`](#connect) | Connects to PostgreSQL using the credentials specified in `:new(...)`. |
| [`postgres:disconnect()`](#disconnect) | Closes the socket to the server if one is open. |
| [`postgres:keepalive(...)`](#keepalive) | Relinquishes socket to OpenResty socket pool using `setkeepalive`. |
| [`postgres:query(query_string, ...)`](#query) | Sends a query to the server with optional parameters. |
| [`postgres:as_ident(val)`](#as-ident) | Escapes a Lua value for use as a PostgreSQL identifier. |
| [`as_array(tbl)`](#as-array) | Escapes a Lua table for use as a PostgreSQL array value. |
| [`as_json(tbl)`](#as-json) | Escapes a Lua table for use as a PostgreSQL JSON value. |
| [`as_hstore(tbl)`](#as-hstore) | Escapes a Lua table for use as a PostgreSQL hstore value. |
| **[Old string concatenation methods](using-string-concatenation-to-generate-queries)** | |
| [`postgres:escape_identifier(val)`](#escape-ident) | Escapes a Lua value for use as a PostgreSQL identifier. |
| [`postgres:escape_literal(val)`](#escape-literal) | Escapes a Lua value for use as a PostgreSQL value. |

## External functions for encoding/decoding

| function | description
| --- | ---
| [`as_array(tbl)`](#as-array) | Escapes a Lua table for use as a PostgreSQL array value. |
| [`as_json(tbl)`](#as-json) | Escapes a Lua table for use as a PostgreSQL JSON value. |
| [`as_hstore(tbl)`](#as-hstore) | Escapes a Lua table for use as a PostgreSQL hstore value. |
| [`decode_json(tbl)`](#decode-json) | Converts a PostgreSQL json or jsonb result value to a Lua table. |
| [`decode_hstore(tbl)`](#decode-hstore) | Converts a PostgreSQL hstore result value to a Lua table. |
| **[Old string concatenation methods](using-string-concatenation-to-generate-queries)** | |
| [`encode_array(tbl)`](#encode-array) | Escapes a Lua table for use as a PostgreSQL array value. |
| [`encode_json(tbl)`](#encode-json) | Escapes a Lua table for use as a PostgreSQL json value. |
| [`encode_hstore(tbl)`](#encode-hstore) | Escapes a Lua table for use as a PostgreSQL hstore value. |

---

## `new(options={})`

Creates a new `Postgres` object. Does not connect automatically. Takes a table
of options. The table can have the following keys:

* `"host"`: the host to connect to (default: `"127.0.0.1"`)
* `"port"`: the port to connect to (default: `"5432"`)
* `"user"`: the database username to authenticate (default: `"postgres"`)
* `"database"`: the database name to connect to **required**
* `"password"`: password for authentication, optional depending on server configuration
* `"ssl"`: enable ssl (default: `false`)
* `"ssl_verify"`: verify server certificate (default: `nil`)
* `"ssl_required"`: abort the connection if the server does not support SSL connections (default: `nil`)
* `"pool"`: optional name of pool to use when using OpenResty cosocket (defaults to `"#{host}:#{port}:#{database}"`)
* `"socket_type"`: optional, the type of socket to use, one of: `"nginx"`, `"luasocket"`, `cqueues` (default: `"nginx"` if in nginx, `"luasocket"` otherwise)

### Example

```lua
  local pgmoon = require("pgmoon")
  local pg = pgmoon.new({ database = "demo" })
```

---

## <a name="connect"></a>`success, err = postgres:connect()`

Connects to the Postgres server using the credentials specified in the call to
`new`. On success returns `true`, on failure returns `nil` and the error
message.

### Example

```lua
  local pgmoon = require("pgmoon")
  local pg = pgmoon.new({ database = "demo" })
  assert(pg:connect())
```

---

## <a name="disconnect"></a>`success, err = pg:disconnect()`

Closes the socket to the server if one is open. No other methods should be
called on the object after this other than another call to connect.

### Example

```lua
  assert(pg:connect())
  ...
  pg:disconnect()
```

---

## <a name="keepalive"></a>`success, err = pg:keepalive(...)`

Relinquishes socket to OpenResty socket pool via the [`setkeepalive`](https://github.com/openresty/lua-nginx-module#tcpsocksetkeepalive) method. Any arguments passed here (if any) are also passed to `setkeepalive`.

### Example

```lua
  assert(pg:connect())
  ...
  pg:keepalive()  -- instead of pg:disconnect()
```

---

## <a name="query"></a>`result, num_queries = pg:query(query_string, ...)`
## `result, err, partial, num_queries = pg:query(query_string, ...)`

Sends a query to the server. On failure returns `nil` and the error message.

On success returns a result depending on the kind of query sent.

`SELECT` queries, `INSERT` with `returning`, or anything else that returns a
result set will return an array table of results. Each result is a hash table
where the key is the name of the column and the value is the result for that
row of the result.

### Examples

```lua
local res = pg:query("select id, name from users")
```

Might return:

```lua
{
  {
    id = 123,
    name = "Leafo"
  },
  {
    id = 234,
    name = "Lee"
  }
}
```

Any queries that affect rows like `UPDATE`, `DELETE`, or `INSERT` return a
table result with the `affected_rows` field set to the number of rows affected.


```lua
local res = pg:query("delete from users")
```

Might return:

```lua
{
  affected_rows = 2
}
```

Any queries with no result set or updated rows will return `true`.

This method also supports sending multiple queries at once by separating them
with a `;`. The number of queries executed is returned as a second return value
after the result object. When more than one query is executed then the result
object changes slightly. It becomes a array table holding all the individual
results:

```lua
local res, num_queries = pg:query([[
  select id, name from users;
  select id, title from posts
]])
```

Might return:

```lua
num_queries = 2

res = {
  {
    {
      id = 123,
      name = "Leafo"
    },
    {
      id = 234,
      name = "Lee"
    }
  },
  {
    {
      id = 546,
      title = "My first post"
    }
  }
}
```

Similarly for queries that return affected rows or just `true`, they will be
wrapped up in an addition array table when there are multiple of them. You can
also mix the different query types as you see fit.

Because Postgres executes each query at a time, earlier ones may succeed and
further ones may fail. If there is a failure with multiple queries then the
partial result and partial number of queries executed is returned after the
error message.

---

## <a name="as-ident"></a>closure = pg:as_ident(val)

Escapes a Lua value for use as a PostgreSQL identifier. This includes things like
table or column names where you are passing parameterized values to generate
your database query. This does not include regular values as they do not need an
explicit escape process with parameterized queries. Identifier escaping is
required when names collide with built in language keywords.

### Example

```lua
local result = pg:query("select id, name from $1", pg:as_ident("users"))
```

This would send the query `select id, name from "users"` to PostgreSQL and
return the appropriate result.

---

## <a name="escape-literal"></a>escaped = pg:escape_literal(val)

Escapes a Lua value for use as a Postgres value
[concatenated into a query](#using-string-concatenation-to-generate-queries)
string. When sending user-provided data into a query you should use this method
to avoid [SQL injection vulnerabilities](https://en.wikipedia.org/wiki/SQL_injection).

**Warning: Do not use this method with parameterized queries.**

---

## <a name="escape-literal"></a>escaped = pg:escape_identifier(val)

Escapes a Lua value for use as a PostgreSQL identifier. This includes things like
table or column names where you are
[concatenating strings](#using-string-concatenation-to-generate-queries) to generate
your database query. This does not include regular values, you should use
`escape_literal` for that. Identifier escaping is required when names collide with
built in language keywords.

**Warning: Do not use this method with parameterized queries. Use `pg:as_identifier(val)` instead.**

---

## str = tostring(postgres)

Returns string representation of current state of `Postgres` object instance.

---

# Data Types

PostgreSQL has a very rich set of types built in. pgmoon will do its best to
convert any PostgreSQL types into the appropriate Lua type.

## Retrieving Values

All integer, floating point, and numeric types returned from database queries
are converted into Lua's number type. The boolean type is converted into a Lua
boolean. The JSON type is decoded into a Lua table using [Lua CJSON][1]. Lua
tables can be encoded to [JSON](#JSON) or to [hstore](#hstore) as described below.

Any returned array types from queries are automatically converted to Lua array
tables. If you need to encode an array in Lua to Postgres' array syntax you can
use the [`pgmoon.arrays`](#Arrays) module.

Any other types are returned as Lua strings.

## Querying the Database

### Booleans

```lua
pg:query("select * from cars where manual_transmission = $1 and hard_top = $2",  true, false)
```

### Numbers

```lua
pg:query("select * from cars where cylinders = $1 and displacement = $2",  6, 2.5)
```

### Strings

```lua
pg:query("select * from cars where make = $1 and model = $2",  "Honda", "Odyssey")
```

### <a name="as-array"></a>Arrays

Arrays are automatically decoded when they are returned from a query. Numeric,
string, and boolean types are automatically loaded accordingly. Nested arrays
are also supported.

Use `as_array` to encode a Lua table to array syntax for a query:

```lua
local as_array = require("pgmoon.arrays").as_array
local my_array = {1,2,3,4,5}
pg:query("insert into some_table (some_arr_col) values($1)",  as_array(my_array))
```

### <a name="as-json"></a>JSON

`json` and `jsonb` types are automatically decoded when they are returned from
a query.

Use `as_json` to encode a Lua table to the JSON syntax for a query:

```lua
local as_json = require("pgmoon.json").as_json
local my_tbl = {hello = "world"}
pg:query("insert into some_table (some_json_col) values($1)", as_json(my_tbl))
```

<a name="decode-json"></a>
You can manually decode a PostgreSQL json value from string using the
`decode_json(tbl)` function.

```lua
local decode_json = require("pgmoon.json").decode_json
local res = pg:query("select * from some_table")
local json_tbl = decode_json(res[1].json_col)
```

### <a name="as-hstore"></a>hstore

Because `hstore` is an extension type, a query is required to find out the type
id before pgmoon can automatically decode it. Call the `setup_hstore` method on
your connection object after connecting to set it up.

```lua
local pgmoon = require("pgmoon")
local pg = pgmoon.new(auth)
pg:connect()
pg:setup_hstore()
```

Use `as_hstore(val)` to encode a Lua table into hstore syntax when updating and
inserting:

```lua
local as_hstore = require("pgmoon.hstore").as_hstore
local tbl = {foo = "bar"}
pg:query("insert into some_table (hstore_col) values($1)", as_hstore(tbl))
```

<a name="decode-hstore"></a>
You can manually decode a hstore value from string using the `decode_hstore(tbl)`
function. This is only required if you didn't call `setup_hstore`.

```lua
local decode_hstore = require("pgmoon.hstore").decode_hstore
local res = pg:query("select * from some_table")
local hstore_tbl = decode_hstore(res[1].hstore_col)
```

## Using String Concatenation to Generate Queries

**Warning: Concatenating strings for database queries is more error prone than
parameterized queries without improving speed or readability.**

Parameterized queries safely and automatically encode values for use with
PostgreSQL queries. If you are concatenating strings to generate your database
query, be sure to use `postgres:escape_literal(val)` or similar method calls
to avoid potential SQL injection vulnerabilities.

```lua
local car_table = "cars"
local manual    = true
local cylinders = 6
local car_make  = "Honda"

local result = pg:query("select * from " .. pg:escape_identifier(car_table) ..
                        " where manual_transmission = " .. pg:escape_literal(manual) ..
                        " and cyliders = " .. pg:escape_literal(num_cylinders) ..
                        " and make = " .. pg:escape_literal(car_make))
```

## Converting `NULL`s

By default `NULL`s in Postgres are converted to `nil`, meaning they aren't
visible in the resulting tables. If you want to convert `NULL`s to some visible
value set `convert_null` to `true` on the `Postgres` object:

```lua
pg.convert_null = true
local res = pg:query("select NULL the_null")

assert(pg.NULL == res[1].the_null)
```

As shown above, the `NULL` value is set to `pg.NULL`. You can change this value
to make pgmoon use something else as `NULL`. For example if you're using
OpenResty you might want to reuse `ngx.null`.

If the `NULL` value is required in a query parameter, you can pass the `Postgres` object's `NULL`
property:

```lua
local res = pg:query("select coalesce($1, 'example') AS val", pg:NULL)

assert("example" == res[1].val)
```

Passing `nil` is error prone due to the way Lua handles array values; trailing `nil`s are always
omitted. By passing `pg:NULL` your `NULL` value will always be processed by pgmoon as intended. So
for values that may be `NULL`:

```lua
local res = pg:query("insert into log_table (ip, url, referrer) VALUES($1, $2, $3)",
                     ngx.var.remote_addr,
                     ngx.var.uri,
                     ngx.req.get_headers()["Referer"] or pg:NULL)
```

# References

* [1] https://www.kyne.com.au/~mark/software/lua-cjson-manual.html