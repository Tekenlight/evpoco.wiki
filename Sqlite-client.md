Library to interface with a Sqlite file database.
Provides two submodules, Connection and Statement. Connection module is useful to acquire connections and to prepare statements, while the stament module is useful to execute the prepared statements and fetch results

The library is inspired by the design and is a modification of the library [luadbi](https://github.com/mwild1/luadbi)

While luadbi implements sequential IO, evsqlite provides asynchronous IO on SQLITE database
The implementations is still a prototype and needs to be completed
* Datatypes
* Testing

## Synposis
```
local ffi = require("ffi");
local db = require('rdbms_interface');

local sqlite_connection = db.Connect('sqlite', 'test.db');
/* test.db is the file containing the database being opened */

ffi.cdef[[
void * pin_loaded_so(const char * );
]]
local flg, lib = pcall(ffi.C.pin_loaded_so, ffi.cast("const char*", "libevsqlite.so"));
if (not flg) then
    error("Could not load library [libevsqlite.so] : "..lib);
end
```

The library is maintained per instance of evlua/evluaserver and will not get reinitialized if already initialized once ([ffi](https://github.com/Tekenlight/luaffifb) is the foreign function interface to lua)
The function pin_loaded_so ensures that the loaded dll remains in the process and will not get removed once the dlclose function is called, this is necessary to retain some of the static variables initialized in libevpoolrepos.so.

## Connection Operations
### connection.prepare(connection, sql_stmt_source, sql_stmt);
```
Prepares a sql statement to be executed in the database

Paraters:
    connection: userdata
	sql_stmt_srouce: string, used as key to cache prepared statements
	sql_stmt: string, SQL text
Return:
    statement: userdata, handle to a statement ,nil is returned in case of error

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```



## Statement Operations

