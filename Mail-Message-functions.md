A set of functions to manage an email message object

Constructor
```
local mail_message_funcs = platform.mail_message_funcs()
```

### mail_message_funcs.new()
```
Message object constructor

Paraters:
    none
Return:
    email_msg: Handle to an object which manages the content of an email message

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail_message_funcs.get_sender(email_msg)
```
Gets the sender

Paraters:
    email_msg: Handle to an object which manages the content of an email message
Return:
    sender: string

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail_message_funcs.set_sender(email_msg, sender_email_id)
```
Sets the sender email_id

Paraters:
    email_msg: Handle to an object which manages the content of an email message
    sender_email_id: string, email_id of the sender
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail_message_funcs.add_recipient(email_msg, recipient_email_id, recipient_type)
```
Adds the passed email id to the list of recipients

Paraters:
    email_msg: Handle to an object which manages the content of an email message
    recipient_email_id: string
    recipient_type: TO - 0, CC - 1, BCC - 2
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail_message_funcs.get_recipients(email_msg))
```
Fetches the list of recipients

Paraters:
    email_msg: Handle to an object which manages the content of an email message
Return:
    recipients: A lua table of the form { address, real_name, recipient_type }

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail_message_funcs.set_subject(email_msg, subject_line)
```
Sets the subject line

Paraters:
    email_msg: Handle to an object which manages the content of an email message
    subject_line: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail_message_funcs.add_content(email_msg, email_content)
```
Adds the email content

Paraters:
    email_msg: Handle to an object which manages the content of an email message
    email_content: string
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

### mail_message_funcs.add_attachment(emai_msg, attachment_data, size, attachment_name, content_type)
```
Adds an attachment to the list of attachments to be sent

Paraters:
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

### mail_message_funcs.serialize_message(email_msg)
```
Converts the email_msg to a chunked memory string

Paraters:
    email_msg: Handle to an object which manages the content of an email message
Return:
    seraialized_mail_msg: chunked_memory_stream

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```

