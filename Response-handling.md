Provides a set of functions to access the contents of an HTTP response

The response object is accessed on in server side code as follows
```
local response = platform.get_http_response();
```

On the client side it is returned by  ***platform.receive_http_response*** as follows
```
local response = platform.receive_http_response(http_conn, recv_timeout);
```

### response.get\_chunked\_trfencoding(response);
```
Gets if the header field "transfer-encoding" is set to "chunked"

Parameters:
    response: handle to HTTP response object
Return:
    flg: boolean, true in case of chunked transfer encoding, false otherwise

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall

```

### response.get\_content\_length(response);
```
Fetches the value of header field "Content-Length", in case of fixed length encoding of
response body


Parameters:
    response: handle to HTTP response object
Return:
    length: Integer, length of the response body

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get\_content\_type(response);
```
Gets the value of the header field "Content-Type"

Parameters:
    response: handle to HTTP response object
Return:
    type: string, value of content type,
          e.g. application/json, multipart/form-data, application/x-www-form-urlencoded ...

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get\_cookies(response);
```
Fetches a table of cookies set in the response message header

Parameters:
    response: handle to HTTP response object
Return:
    cookies: table, collection
             { (name, version, comment, domain, path, priority, secure, maxage, httponlt) }
             of cookies

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get\_hdr\_field(response, name);
```
Generic function to get the value of a given header field

Parameters:
    response: handle to HTTP response object
    name: string, the name of the header field
Return:
    value: string, value of the header field if present, else ""

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get\_hdr\_fields(response);
```
Generic function to get all header fields of a message

Parameters:
    response: handle to HTTP response object
Return:
    hdr_flds: table, a collection { (n,v) } of all header fields

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get\_keep\_alive(response);
```
Checks whether the value of the header field "Connection" is set to "keep-alive" or
version is HTTP 1.1 and value of the field "Connection" is not set to "Close"

Parameters:
    response: handle to HTTP response object
Return:
    flg: boolean, true if keep-alive is set, false otherwise

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get\_message\_body\_str(response);
```
Retrieves the response body as a lua string.

Parameters:
    response: handle to HTTP response object
Return:
    body_str: string, response body

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get\_status(response);
```
Fetches the value of response-status set in the input object

Parameters:
    response: handle to HTTP response object
Return:
    status: integer

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get\_trf\_encoding(response);
```
Retrieves the value of the header field "Transfer-Encoding"

Parameters:
    response: handle to HTTP response object
Return:
    encoding: string, "chunked" or "identity"

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get\_version(response);
```
Retrieve the HTTP Version mentioned in the start line of the HTTP message

Parameters:
    response: handle to HTTP response object
Return:
    version: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.read(response);
```
Reads the next incremental 4096 (max) bytes of the response body as a string
If the requirement is to read the body as a binary buffer use response.read_buff

NOTE: the buffer returned is ephemeral in nature, therefore, it should be used immediately
after the all to request.read. There is no guarantee of the buffer retaining the value
after calls to other API.

Parameters:
    response: handle to HTTP response object
Return:
    body: string 

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.read\_buff(request);
```
Reads the next incremental 4096 (max) bytes of the response body as a binary data buffer
If the available data is less than 4096 then as much data available is read.

NOTE: the buffer returned is ephemeral in nature, therefore, it should be used immediately
after the all to request.read_buff. There is no guarantee of the buffer retaining the value
after calls to other API.

Parameters:
    response: handle to HTTP response object
Return:
    body: lightuserdata (pointer to the data buffer), nil is returned in case of no data
	size: integer, number of bytes read,  (not returned in case of no data)

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.send(response);
```
Sends the response header to the peer for a server response
Essentially server response is expected to be sent in 2 steps
Step 1: status line and header as part of response:send(), and
Step 2: Response body as part of response:write()

Parameters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set\_chunked\_trfencoding(response);
```
Sets value of the header field "Transfer-Encoding" to "chunked"

Parameters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set\_content\_length(response, length);
```
Sets value of the header field "Content-Length" to the passed length

Parameters:
    response: handle to HTTP response object
    length: integer
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set\_content\_type(response, content\_type);
```
Sets the value of the header field "Content-Type", to the passed type

Parameters:
    response: handle to HTTP response object
    content_type: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set\_date(response, date\_string);
```
Sets the date and time of the server response

Parameters:
    response: handle to HTTP response object
    date_string: string representation of date
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set\_hdr\_field(response, hdr\_field, value);
```
Generic function to set the value of a given header field

Parameters:
    response: handle to HTTP response object
Return:
    hdr_fld_name: string
    value: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set\_keep\_alive(response);
```
Sets the value of the header field "Connection" to "keep-alive"

Parameters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set\_status(response, value);
```
Sets the "status" of the response to the passed value

Parameters:
    response: handle to HTTP response object
    value: integer, (one of valid HTTP response status values, 100s, 200s, 300s, 400s and 500s
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set\_trf\_encoding(response, encoding\_type);
```
Sets the value of the header field "Transfer-Encoding" to the passed input

Parameters:
    response: handle to HTTP response object
Return:
    none
    encoding_type: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set\_version(response, version);
```
Sets the HTTP version of the message to the value as passed in the version

Parameters:
    response: handle to HTTP response object
Return:
    none
    version: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.write(response, data, [size]);
```
Writes the passed data to the request stream
if the size is specified the data is assumed to be an allocated buffer containing binary data

Parameters:
    response: handle to HTTP response object
    string_data: string or userdata, depending on whether size is presnt or not
    size: integer, optional (used while sending binary responses)
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```


