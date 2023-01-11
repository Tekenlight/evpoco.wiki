Provides a set of functions to access the contents of an HTTP request
It provides the caller with various facilities inclusive of functions to deal with multipart requests

The request object is accessed on in server side code as follows
```
local request = platform.get_http_request();
```

On the client side it is returned by  ***platform.receive_http_response*** as follows
```
local response = platform.receive_http_response(http_conn, recv_timeout);
```

### response.get_chunked_trfencoding(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get_content_length(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get_content_type(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get_cookies(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get_hdr_field(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get_hdr_fields(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get_keep_alive(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get_message_body_str(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get_status(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get_trf_encoding(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.get_version(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.read(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.send(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set_chunked_trfencoding(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set_content_length(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set_content_type(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set_date(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set_hdr_field(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set_keep_alive(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set_status(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set_trf_encoding(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.set_version(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### response.write(response);
```

Paraters:
    response: handle to HTTP response object
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```


