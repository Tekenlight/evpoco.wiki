A set of functions to manage an email message object

Constructor
```
local mail_message_funcs = platform.mail_message_funcs()
```

### mail\_message\_funcs.new()
```
Message object constructor

Parameters:
    none
Return:
    email_msg: Handle to an object which manages the content of an email message

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail\_message\_funcs.get\_sender(email\_msg)
```
Gets the sender

Parameters:
    email_msg: Handle to an object which manages the content of an email message
Return:
    sender: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail\_message\_funcs.set\_sender(email\_msg, sender\_email\_id)
```
Sets the sender email_id

Parameters:
    email_msg: Handle to an object which manages the content of an email message
    sender_email_id: string, email_id of the sender
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail\_message\_funcs.add\_recipient(email\_msg, recipient\_email\_id, recipient\_type)
```
Adds the passed email id to the list of recipients

Parameters:
    email_msg: Handle to an object which manages the content of an email message
    recipient_email_id: string
    recipient_type: TO - 0, CC - 1, BCC - 2
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail\_message\_funcs.get\_recipients(email\_msg))
```
Fetches the list of recipients

Parameters:
    email_msg: Handle to an object which manages the content of an email message
Return:
    recipients: A lua table of the form { address, real_name, recipient_type }

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail\_message\_funcs.set\_subject(email\_msg, subject\_line)
```
Sets the subject line

Parameters:
    email_msg: Handle to an object which manages the content of an email message
    subject_line: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail\_message\_funcs.add\_content(email\_msg, email\_content)
```
Adds the email content

Parameters:
    email_msg: Handle to an object which manages the content of an email message
    email_content: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail\_message\_funcs.add\_attachment(email\_msg, attachment\_data, size, attachment\_name, content\_type)
```
Adds an attachment to the list of attachments to be sent

Parameters:
    email_msg: Handle to an object which manages the content of an email message
    attachment_data: userdata
    size: integer
    attachment_name: string
    content_type: string, MIME type
Return:
    flg: boolean, true in case of chunked transfer encoding, false otherwise

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail\_message\_funcs.serialize\_message(email\_msg)
```
Converts the email_msg to a chunked memory string

Parameters:
    email_msg: Handle to an object which manages the content of an email message
Return:
    seraialized_mail_msg: chunked_memory_stream

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

