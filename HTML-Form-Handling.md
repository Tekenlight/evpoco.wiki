Set of functions to manage a HTML form that is submitted by the client (typically a browser)
Deals with form fields

The form object is acquired in the server code in the following method

```
local request = platform.get_http_request();
local form = request:parse_req_form();
```
