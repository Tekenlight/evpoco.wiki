A small library to upgrade an opened socket connectionton TLS protocol.
Once the TLS handshake is done and session is established via the TCP connection, encryption and decryption of plaintext being sent and received is taken care by the ss\_ptr abstraction of evpoco and nothing else needs to be done by the programmer.

Exposes one function that performs the TLS handshake on a freshly opened socket.

## Synopsis
```
local netssl = require('libevlnetssl');
```

## Operations

### netssl.connect\_TLS(ss);
```
Upgrades the socket handle passed as input to TLS protocol

Parameters:
    ss: streamsocket
Return:
    none

ERROR:
    Exceptions are thrown upon error, which can be caught via mechanism of pcall/xpcall
```
