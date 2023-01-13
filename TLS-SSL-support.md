A small library to upgrade an opened socket connectionto TLS protocol.

Exposes one function that performs the TLS handshake on a freshly opened socket.

## Synopsis
```
local netssl = require('libevlnetssl');
```

## Operations

### netssl.connect_TLS(ss);
```
Upgrades the socket handle passed as input to TLS protocol

Paraters:
    ss: streamsocket
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```
