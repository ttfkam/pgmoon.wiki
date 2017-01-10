# pgmoon

[![Build Status](https://travis-ci.org/leafo/pgmoon.svg?branch=master)](https://travis-ci.org/leafo/pgmoon)

pgmoon is a PostgreSQL client library written in pure [Lua][] ([MoonScript][]).

pgmoon was originally designed for use in [OpenResty][] to take advantage of
the [cosocket api][1] to provide asynchronous queries but it also works in the
regular Lua environment as well using [LuaSocket][] (and optionally
[LuaCrypto][] for MD5 authentication and [LuaSec][] for SSL connections).
pgmoon can also use [cqueues][]' socket when passed `"cqueues"` as the socket
type when instantiating.

It's a perfect candidate for running your queries both inside OpenResty's
environment and on the command line (eg. tests) in web frameworks like [Lapis][].

## [[Install]]

```bash
$ luarocks install pgmoon
```

## Usage

```lua
local pgmoon = require("pgmoon")
local pg = pgmoon.new({
  host = "10.0.4.37",  -- default is "127.0.0.1"
  port = "5432",       -- default is "5432"
  database = "mydb",
  user = "postgres"
})
assert(pg:connect())
local res = assert(pg:query("select * from users where username = $1", "leafo"))
ngx.print(res[1].email)
pg:disconnect()
```

### SSL connections

pgmoon can establish an SSL connection to a Postgres server. It can also refuse
to connect to it if the server does not support SSL.
Just as pgmoon depends on LuaSocket for usage outside of OpenResty, it depends
on LuaSec for SSL connections in such contexts.

```lua
local pgmoon = require("pgmoon")
local pg = pgmoon.new({
  host = "127.0.0.1",
  ssl = true, -- enable SSL
  ssl_verify = true, -- verify server certificate
  ssl_required = true, -- abort if the server does not support SSL connections
  cafile = "...", -- certificate authority (LuaSec only)
  cert = "...", -- client certificate (LuaSec only)
  key = "...", -- client key (LuaSec only)
})
assert(pg:connect())
```

In OpenResty, make sure to configure the [lua_ssl_trusted_certificate][]
directive if you wish to verify the server certificate, as the LuaSec-only
options become irrelevant in that case.

### Connection Pooling

If you are using OpenResty you can relinquish the socket after you
are done with it so it can be reused in future requests with built-in connection pooling:

```lua
local pgmoon = require("pgmoon")
local pg = pgmoon.new(options)
local res = assert(pg:query("select * from users where username = $1", "leafo"))
ngx.print(res[1].email)
pg:keepalive()  -- instead of pg:disconnect()
```

Alternatively whether using OpenResty or not, you can use 3rd party connection pooling with
[PgBouncer][] or — for more complex installations — [Pgpool][].

### Authentication types

Postgres has several authentication methods. pgmoon currently supports
Trust and MD5 authentication.

## [[API Reference]]

# Project Info

## Contact

Author: Leaf Corcoran (leafo) ([@moonscript](http://twitter.com/moonscript))
Email: leafot@gmail.com
Homepage: <http://leafo.net>

## [[Changelog]]

## License (MIT)

Copyright (C) 2016 by Leaf Corcoran

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.


  [1]: https://github.com/openresty/lua-nginx-module#ngxsockettcp
  [LuaSocket]: http://w3.impa.br/~diego/software/luasocket/
  [LuaCrypto]: http://mkottman.github.io/luacrypto/
  [Lapis]: https://leafo.net/lapis
  [OpenResty]: https://openresty.org/
  [LuaSec]: https://github.com/brunoos/luasec
  [lua_ssl_trusted_certificate]: https://github.com/openresty/lua-nginx-module#lua_ssl_trusted_certificate
  [cqueues]: http://25thandclement.com/~william/projects/cqueues.html
  [Lua]: https://www.lua.org/
  [MoonScript]: https://moonscript.org/
  [PgBouncer]: https://pgbouncer.github.io/
  [Pgpool]: http://www.pgpool.net/mediawiki/index.php/Main_Page
