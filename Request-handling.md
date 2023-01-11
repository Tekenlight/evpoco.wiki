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


### request.get_chunked_trfencoding(request);
```
Gets if the header field "transfer-encoding" is set to "chunked"

Paraters:
    request: handle to HTTP request object
Return:
    flg: boolean, true in case of chunked transfer encoding, false otherwise

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_content_length(request);
```
Fetches the value of header field "Content-Length", in case of fixed length encoding of
request body

Paraters:
    request: handle to HTTP request object
Return:
    length: Integer, length of the request body

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_content_type(request);
```
Gets the value of the header field "Content-Type"

Paraters:
    request: handle to HTTP request object
Return:
    type: string, value of content type, e.g. application/json, multipart/form-data, application/x-www-form-urlencoded ...

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_cookies(request);
```
Fetches a table of cookies set in the request message header

Paraters:
    request: handle to HTTP request object
Return:
    cookies: table, collection { (n,v) } of cookies

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_expect_continue(request);
```
Checks if the header field "Expect" is set to "100-continue"

Paraters:
    request: handle to HTTP request object
Return:
    flg: boolean, true if value is "100-continue", else false

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_hdr_field(request, name);
```
Generic function to get the value of a given header field

Paraters:
    request: handle to HTTP request object
    name: string, the name of the header field
Return:
    value: string, value of the header field if present, else ""

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_hdr_fields(request);
```
Generic function to get all header fields of a message

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_host(request);
```
Gets the value of the header field "Host"

Paraters:
    request: handle to HTTP request object
Return:
    host: string, value of the field "Host"

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_keep_alive(request);
```
Checks whether the value of the header field "Connection" is set to "keep-alive" or
version is HTTP 1.1 and value of the field "Connection" is not set to "Close"

Paraters:
    request: handle to HTTP request object
Return:
    flg: boolean, true if keep-alive is set, false otherwise

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_message_body_str(request);
```
Retrieves the request body as a lua string.

Paraters:
    request: handle to HTTP request object
Return:
    body_str: string, request body

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_method(request);
```
Retrieves the request method

Paraters:
    request: handle to HTTP request object
Return:
    method: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_part(request, part_name);
```
Retrieves information about a named part of a multipart HTTP request

Paraters:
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

### request.get_part_names(request);
```
Gets an array of names of parts in a multipart HTTP request

Paraters:
    request: handle to HTTP request object
Return:
    [name] : Array (lua table) of part names

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_query_parameters(request);
```
Gets set of query parameters of a given HTTP request

Paraters:
    request: handle to HTTP request object
Return:
    query_params: table, a collection { (n,v) } of all query params

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_trf_encoding(request);
```
Retrieves the value of the header field "Transfer-Encoding"

Paraters:
    request: handle to HTTP request object
Return:
    encoding: string, "chunked" or "identity"

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_uri(request);
```
Get the URI mentioned in the request line of the HTTP request

Paraters:
    request: handle to HTTP request object
Return:
    uri: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.get_version(request);
```
Retrieve the HTTP Version mentioned in the start line of the HTTP message

Paraters:
    request: handle to HTTP request object
Return:
    version: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### [httpform](https://github.com/Tekenlight/evpoco/wiki/HTML-Form-Handling) request.parse_req_form(request);
```
Parses the HTTP request body and generates a HTTP form object.

Paraters:
    request: handle to HTTP request object
Return:
    httpform: handle to HTTP form object

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.read(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set_chunked_trfencoding(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set_content_length(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set_content_type(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set_expect_continue(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set_hdr_field(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set_host(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set_keep_alive(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set_method(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set_trf_encoding(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set_uri(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.set_version(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### request.write(request);
```

Paraters:
    request: handle to HTTP request object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```



