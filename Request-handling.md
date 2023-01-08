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




