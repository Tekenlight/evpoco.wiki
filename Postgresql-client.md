Library to interface with a Postgresql database. The library ***supports versions 12 and 14***
Provides two submodules, Connection and Statement. Connection module is useful to acquire connections and to prepare statements, while the stament module is useful to execute the prepared statements and fetch results

## Synopsis
```
local ffi = require("ffi");
local pg_lib = package.loadlib('libevpostgres.so','luaopen_evrdbms_postgres')();
ffi.cdef[[
void * pin_loaded_so(const char * );
]]
local flg, lib = pcall(ffi.C.pin_loaded_so, ffi.cast("const char*", "libevpostgres.so"));
if (not flg) then
    error("Could not load library [libevpostgres.so] : "..lib);
end
```
The repository is maintainer per instance of evlua/evluaserver and will not get reinitialized if already initialized once ([ffi](https://github.com/Tekenlight/luaffifb) is the foreign function interface to lua)
The function pin_loaded_so ensures that the loaded dll remains in the process and will not get removed once the dlclose function is called, this is necessary to retain some of the static variables initialized in libevpoolrepos.so.

## Connection Establishment
### pg_lib.new(host, port, dbname, user, password);
```
This function opens a new database connection to the server using the parameters

Paraters:
    host: string
    port: string
    dbname: string
    user: string
    password: string
Return:
    conn: connection handle, nil is returned in case of error

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

## Connection Operations

## Statement Operations

