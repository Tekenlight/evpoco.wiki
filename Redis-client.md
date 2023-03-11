Library to interface and exchange data with a Redis server

## Synopsis
```
local ffi = require("ffi");

local evredis_init = package.loadlib('libevredis.so','luaopen_evredis');
local loaded, evredis = pcall(evredis_init);
if(not loaded) then
    error("Could not load library");
end

ffi.cdef[[
void * pin_loaded_so(const char * libname);
]]
local libname = 'libevredis.so';
local loaded, lib = pcall(ffi.C.pin_loaded_so, libname);
if (not loaded) then
    error("Could not load library [libevredis.so] : "..lib);
end

```

The library is maintained per instance of evlua/evluaserver and will not get reinitialized if already initialized once ([ffi](https://github.com/Tekenlight/luaffifb) is the foreign function interface to lua)
The function pin_loaded_so ensures that the loaded dll remains in the process and will not get removed once the dlclose function is called, this is necessary to retain some of the static variables initialized in libevpoolrepos.so.


## Connection Establishment
### evredis.new(host, port, dbname, user, password);
```
Opens a new redis connection to the server using the parameters
local connection = evredis.new(host, port, dbname, user, password);

Parameters:
    host: string
    port: string
    dbname: string
    user: string
    password: string
Return:
    connection: userdata, connection handle, nil is returned in case of error

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

## Connection Operations
### connection.ping(connection);
```
Checks if the connection is live

Parameters:
    connection: userdata
Return:
    flg: boolean, true if live

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### connection.debug\_conn(connection);
```
Prints the properties of a redis connection to standard output

Parameters:
    connection: userdata
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### connection.close(connection);
```
Closes the database connection

Parameters:
    connection: userdata
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

## Data aaccess operations
### connection.transcieve(connection);
```
Single interface to send query and retrieve response fromn REDIS server.
The caller can construct different queries as supported by REDIS and interact
with the server.

Parameters:
    connection: userdata
    query: string, REDIS query
Return:
    status: boolean, true in case of successful operation, false otherwise
    data: can be string, integer, boolean, number or a table, based on response,
	msg:  nil in case of successful transcieve, error message otherwise

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```


