Provides a set of functions to access the contents of an HTTP request
It provides the caller with various facilities inclusive of functions to deal with multipart requests

The request object is either created afresh in case of a client as follows
```
local request = platform.new_request();
```

Or it is accessed on in server side code as follows
```
local request = platform.get_http_request();
```


### request.get\_chunked\_trfencoding(request);
```
Gets if the header field "transfer-encoding" is set to "chunked"

Parameters:
    request: handle to HTTP request object
Return:
    flg: boolean, true in case of chunked transfer encoding, false otherwise

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_content\_length(request);
```
Fetches the value of header field "Content-Length", in case of fixed length encoding of
request body

Parameters:
    request: handle to HTTP request object
Return:
    length: Integer, length of the request body

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_content\_type(request);
```
Gets the value of the header field "Content-Type"

Parameters:
    request: handle to HTTP request object
Return:
    type: string, value of content type, e.g. application/json, multipart/form-data, application/x-www-form-urlencoded ...

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_cookies(request);
```
Fetches a table of cookies set in the request message header

Parameters:
    request: handle to HTTP request object
Return:
    cookies: table, collection { (n,v) } of cookies

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_expect\_continue(request);
```
Checks if the header field "Expect" is set to "100-continue"

Parameters:
    request: handle to HTTP request object
Return:
    flg: boolean, true if value is "100-continue", else false

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_hdr\_field(request, name);
```
Generic function to get the value of a given header field

Parameters:
    request: handle to HTTP request object
    name: string, the name of the header field
Return:
    value: string, value of the header field if present, else ""

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_hdr\_fields(request);
```
Generic function to get all header fields of a message

Parameters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_host(request);
```
Gets the value of the header field "Host"

Parameters:
    request: handle to HTTP request object
Return:
    host: string, value of the field "Host"

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_keep\_alive(request);
```
Checks whether the value of the header field "Connection" is set to "keep-alive" or
version is HTTP 1.1 and value of the field "Connection" is not set to "Close"

Parameters:
    request: handle to HTTP request object
Return:
    flg: boolean, true if keep-alive is set, false otherwise

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_message\_body\_str(request);
```
Retrieves the request body as a lua string.

Parameters:
    request: handle to HTTP request object
Return:
    body_str: string, request body

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_method(request);
```
Retrieves the request method

Parameters:
    request: handle to HTTP request object
Return:
    method: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_part(request, part\_name);
```
Retrieves information about a named part of a multipart HTTP request

Parameters:
    request: handle to HTTP request object
    part_name: string
Return:
    part_data: A lua table of the format { length = <lenght>,
                                           type = <data type of part data>,
                                           name = <string name>,
                                           data = <part data (bytes)>,
                                           params = { (n,v) }
                                         }

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_part\_names(request);
```
Gets an array of names of parts in a multipart HTTP request

Parameters:
    request: handle to HTTP request object
Return:
    [name] : Array (lua table) of part names

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_query\_parameters(request);
```
Gets set of query parameters of a given HTTP request

Parameters:
    request: handle to HTTP request object
Return:
    query_params: table, a collection { (n,v) } of all query params

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_trf\_encoding(request);
```
Retrieves the value of the header field "Transfer-Encoding"

Parameters:
    request: handle to HTTP request object
Return:
    encoding: string, "chunked" or "identity"

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_uri(request);
```
Get the URI mentioned in the request line of the HTTP request

Parameters:
    request: handle to HTTP request object
Return:
    uri: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get\_version(request);
```
Retrieve the HTTP Version mentioned in the start line of the HTTP message

Parameters:
    request: handle to HTTP request object
Return:
    version: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### [htmlform](https://github.com/Tekenlight/evpoco/wiki/HTML-Form-Handling) request.parse\_req\_form(request);
```
Parses the HTTP request body and generates a HTML form object.

Parameters:
    request: handle to HTTP request object
Return:
    htmlform: handle to HTTP form object

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.read(request);
```
Reads the next incremental 4096 (max) bytes of the request body as a string
If the requirement is to read the body as a binary buffer use request.read_buff

NOTE: the buffer returned is ephemeral in nature, therefore, it should be used immediately
after the all to request.read. There is no guarantee of the buffer retaining the value
after calls to other API.

Parameters:
    request: handle to HTTP request object
Return:
    body: string 

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.read\_buff(request);
```
Reads the next incremental 4096 (max) bytes of the request body as a binary data buffer
If the available data is less than 4096 then as much data available is read.

NOTE: the buffer returned is ephemeral in nature, therefore, it should be used immediately
after the all to request.read_buff. There is no guarantee of the buffer retaining the value
after calls to other API.

Parameters:
    request: handle to HTTP request object
Return:
    body: lightuserdata (pointer to the data buffer)
	size: integer, number of bytes read, 

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set\_chunked\_trfencoding(request);
```
Sets value of the header field "Transfer-Encoding" to "chunked"

Parameters:
    request: handle to HTTP request object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set\_content\_length(request, length);
```
Sets value of the header field "Content-Length" to the passed length

Parameters:
    request: handle to HTTP request object
    length: integer
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set\_content\_type(request, content\_type);
```
Sets the value of the header field "Content-Type", to the passed type

Parameters:
    request: handle to HTTP request object
    content_type: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set\_expect\_continue(request);
```
Sets the value of header field "Expect" to "100-continue"

Parameters:
    request: handle to HTTP request object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set\_hdr\_field(request, hdr\_fld\_name, value);
```
Generic function to set the value of a given header field

Parameters:
    request: handle to HTTP request object
    hdr_fld_name: string
    value: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set\_host(request, host\_name);
```
Sets the value of the header field "Host"

Parameters:
    request: handle to HTTP request object
    host_name: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set\_keep\_alive(request);
```
Sets the value of the header field "Connection" to "keep-alive"

Parameters:
    request: handle to HTTP request object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set\_method(request, method\_name);
```
Sets the method of the HTTP request to passed method_name

Parameters:
    request: handle to HTTP request object
    method_name: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set\_trf\_encoding(request, encoding\_type);
```
Sets the value of the header field "Transfer-Encoding" to the passed input

Parameters:
    request: handle to HTTP request object
    encoding_type: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set\_uri(request, uri);
```
Sets the URI of request to the passed input

Parameters:
    request: handle to HTTP request object
    uri: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set\_version(request, version);
```
Sets the HTTP version of the message to the value as passed in the version

Parameters:
    request: handle to HTTP request object
    version: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.write(request, data, [size]);
```
Writes the passed data to the request stream
if the size is specified the data is assumed to be an allocated buffer containing binary data

Parameters:
    request: handle to HTTP request object
    data: string or userdata, depending on whether size is presnt or not
    size: integer, optional (used while sending binary requests)
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall

NOTE:
    TBD: The API needs to be enhanced to handle sending of binary data, currently it supports only
         sending of string data
```



