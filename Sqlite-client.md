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
The function pin\_loaded\_so ensures that the loaded dll remains in the process and will not get removed once the dlclose function is called, this is necessary to retain some of the static variables initialized in libevpoolrepos.so.

## Connection Establishment
### db.New(db\_file\_name, flags);
```
Opens a new database connection to the server using the parameters
local connection = db.New(db_file_name, flags);

Parameters:
    db_file_name: string
    flags: integer
Return:
    connection: userdata, connection handle, nil is returned in case of error

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

## Connection Operations
### connection.prepare(connection, sql\_stmt);
```
Prepares a sql statement to be executed in the database

Parameters:
    connection: userdata
	sql_stmt: string, SQL text
Return:
    statement: userdata, handle to a statement ,nil is returned in case of error

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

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

### connection.quote(connection, sql\_stmt);
```
Escapes the certain characters like single-quote, back-slash etc... in order to make
an SQL statement proper for execution.

Parameters:
    connection: userdata
    sql_stmt: string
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

### connection.autocommit(connection);
```
Sets the connection in autocommit mode

Parameters:
    connection: userdata
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### connection.last\_id(connection);
```
Retrieves the last inserted rowid

Parameters:
    connection: userdata
Return:
    rowid: integer

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### connection.commit(connection);
```
Commits the transaction to database

Parameters:
    connection: userdata
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### connection.rollback(connection);
```
Rolls back the transaction

Parameters:
    connection: userdata
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```


## Statement Operations
### statement.execute(statement);
```
Executes a prepared statement
In case of error, the connection state is marked as having error

Parameters:
    statement, userdata, handle to statement object
Return:
    status: boolean, true - successful, false - otherwise
	[msg]: error message in case of unsuccessful execution

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### statement.rowcount(statement);
```
Returns the number of rows retrieved after the execution of a select operation.

Parameters:
    statement, userdata, handle to statement object
Return:
    count: integer

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### statement.rows(statement, columns);
```
Iterate over returned data returns the data as a numerically indexed table
for row in sth:rows() do
    -- rows() with no arguments (or false) returns
    -- the data as a numerically indexed table
    -- passing it true returns a table indexed by
    -- column names
    print(row[1])
    print(row[2])
end


Parameters:
    statement, userdata, handle to statement object
Return:
    row: table, result row columns numerically indexed in the table or table with named columns
         nil at the end of rows

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### statement.affected(statement);
```
Returns the number of rows affected by an insert, update or delete operation.  
Does not return the number of rows retrieved by a select.

Parameters:
    statement, userdata, handle to statement object
Return:
    row: table, result row columns numerically indexed in the table

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### statement.columns(statement);
```
Returns an ordered table of column names from the result set.

Parameters:
    statement, userdata, handle to statement object
Return:
    column_names: table

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### statement.fetch(statement);
```
Returns the next single row (as a numerically indexed table) in the result set of
a select operation.

Parameters:
    statement, userdata, handle to statement object
Return:
    row: table (numerically indexed), nil in case there are no more rows

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### statement.close(statement);
```
Closes the statement handle.  Once a statement has been closed any further operations
on that object will produce an error.

Parameters:
    statement, userdata, handle to statement object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```


