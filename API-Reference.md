* [Object Model](#object-model)
* [Type Conversion](#type-conversion)

## Object Model

Functions in table returned by `require("pgmoon")`:

<table>
<thead><tr><th>method</th><th>returns</th><th>description</th></tr></thead>
<tbody>
  <tr><td><pre>new(options={})</pre></td>
      <td>Postgres object</td>
      <td>Creates a new `Postgres` object. Does not connect automatically. Takes a table of options.
          The table can have the following keys:
        <ul>
          <li><b>host:</b> the host to connect to (default: `"127.0.0.1"`)
          <li><b>port:</b> the port to connect to (default: `"5432"`)
          <li><b>user:</b> the database username to authenticate (default: `"postgres"`)
          <li><b>database:</b> (required) the database name to connect to
          <li><b>password:</b> password for authentication, optional depending on server configuration
          <li><b>ssl:</b> enable ssl (default: `false`)
          <li><b>ssl_verify:</b> verify server certificate (default: `nil`)
          <li><b>ssl_required:</b> abort the connection if the server does not support SSL connections (default: `nil`)
          <li><b>pool:</b> name of pool to use when using OpenResty cosocket (defaults to `"#{host}:#{port}:#{database}"`)
          <li><b>socket_type:</b> the type of socket to use, one of: "nginx", "luasocket", "cqueues" (default: "nginx" if in nginx, "luasocket" otherwise)
        </ul></td></tr>
</tbody>
</table>

| method | description
| --- | ---
| [`Postgres:new(options={})`](#newoptions) | Creates a new `Postgres` object. Does not connect automatically. |
| `Postgres:connect()` | Connects to the PostgreSQL server using the credentials specified in `:new(...)`. |
| `Postgres:disconnect()` | Closes the socket to the server if one is open. |
| `Postgres:keepalive(...)` | Relinquishes socket to OpenResty socket pool via the `setkeepalive` method. |
| `Postgres:query(query_string, ...)` | Sends a query to the server. |

### `new(options={})`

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

Methods on the `Postgres` object returned by `new`:

### `success, err = postgres:connect()`

Connects to the Postgres server using the credentials specified in the call to
`new`. On success returns `true`, on failure returns `nil` and the error
message.


### `success, err = postgres:disconnect()`

Closes the socket to the server if one is open. No other methods should be
called on the object after this other than another call to connect.


### `success, err = postgres:keepalive(...)`

Relinquishes socket to OpenResty socket pool via the `setkeepalive` method. Any
arguments passed here are also passed to `setkeepalive`.

### `result, num_queries = postgres:query(query_string, ...)`
### `result, err, partial, num_queries = postgres:query(query_string, ...)`

Sends a query to the server. On failure returns `nil` and the error message.

On success returns a result depending on the kind of query sent.

`SELECT` queries, `INSERT` with `returning`, or anything else that returns a
result set will return an array table of results. Each result is a hash table
where the key is the name of the column and the value is the result for that
row of the result.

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


### escaped = postgres:escape_literal(val)

Escapes a Lua value for use as a Postgres value interpolated into a query
string. When sending user provided data into a query you should use this method
to prevent SQL injection attacks.

**Note: you do not need this method when using parameterized queries.**

### escaped = postgres:escape_identifier(val)

Escapes a Lua value for use as a Postgres identifier. This includes things like
table or column names. This does not include regular values, you should use
`escape_literal` for that. Identifier escaping is required when names collide
with built in language keywords.

**Note: you do not need this method when using parameterized queries.**

### str = tostring(postgres)

Returns string representation of current state of `Postgres` object.

## Type Conversion

Postgres has a very rich set of types built in. pgmoon will do its best to
convert any Postgres types into the appropriate Lua type.

All integer, floating point, and numeric types are converted into Lua's number
type. The boolean type is converted into a Lua boolean. The JSON type is
decoded into a Lua table using [Lua CJSON][1]. Lua tables can be encoded to JSON as
described below.

Any array types are automatically converted to Lua array tables. If you need to
encode an array in Lua to Postgres' array syntax you can use the
`pgmoon.arrays` module. See below.

Any other types are returned as Lua strings.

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

### Arrays

Arrays are automatically decoded when they are returned from a query. Numeric,
string, and boolean types are automatically loaded accordingly. Nested arrays
are also supported.

Use `as_array` to encode a Lua table to array syntax for a query:

```lua
local as_array = require("pgmoon.arrays").as_array
local my_array = {1,2,3,4,5}
pg:query("insert into some_table (some_arr_col) values($1)",  as_array(my_array))
```

### JSON

`json` and `jsonb` types are automatically decoded when they are returned from
a query.

Use `as_json` to encode a Lua table to the JSON syntax for a query:

```lua
local as_json = require("pgmoon.json").as_json
local my_tbl = {hello = "world"}
pg:query("insert into some_table (some_json_col) values($1)", as_json(my_tbl))
```

### hstore

Because `hstore` is an extension type, a query is reuired to find out the type
id before pgmoon can automatically decode it. Call the `setup_hstore` method on
your connection object after connecting to set it up.

```lua
local pgmoon = require("pgmoon")
local pg = pgmoon.new(auth)
pg:connect()
pg:setup_hstore()
```

Use `as_hstore` to encode a Lua table into hstore syntax when updating and
inserting:

```lua
local as_hstore = require("pgmoon.hstore").as_hstore
local tbl = {foo = "bar"}
pg:query("insert into some_table (hstore_col) values($1)", as_hstore(tbl))
```

You can manually decode a hstore value from string using the `decode_hstore`
function. This is only required if you didn't call `setup_hstore`.

```lua
local decode_hstore = require("pgmoon.hstore").decode_hstore
local res = pg:query("select * from some_table")
local hstore_tbl = decode_hstore(res[1].hstore_col)
```

### Converting `NULL`s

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

## References

* [1] https://www.kyne.com.au/~mark/software/lua-cjson-manual.html