Library to interface with a Sqlite file database.
Provides two submodules, Connection and Statement. Connection module is useful to acquire connections and to prepare statements, while the stament module is useful to execute the prepared statements and fetch results

The library is inspired by the design and is a modification of the library [luadbi](https://github.com/mwild1/luadbi)

While luadbi implements sequential IO, evsqlite provides asynchronous IO on SQLITE database
The implementations is still a prototype and needs to be completed
* Datatypes
* Testing

