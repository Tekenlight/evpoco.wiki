Platform for running lua code in an asynchronous and event-driven manner.
Much of the code is a fork from https://github.com/pocoproject/poco. Additional features are built on top of the base taken from pocoproject
This module provides 2 components

1. evlua: A standalone component to execute lua code in event-driven manner
2. evluaserver: A HTTP(S) based server that listens to HTTP requests and hands them over to a lua script for processing

The components offer different features to an application

1. [Platform](https://github.com/Tekenlight/evpoco/wiki/Platform): A library that provides a set of API to access platform (os, std library) level functions
	1. [Asynchronous FILE IO](https://github.com/Tekenlight/evpoco/wiki/Asynchronous-File-IO)
	2. [HTML Form handling (Server side / Request only)](https://github.com/Tekenlight/evpoco/wiki/HTML-Form-Handling)
	3. [Server Side (incoming) request](https://github.com/Tekenlight/evpoco/wiki/Request-handling)
	4. [Server Side (outgoing) response](https://github.com/Tekenlight/evpoco/wiki/Response-handling)
	5. [Client-side (outgoing) request](https://github.com/Tekenlight/evpoco/wiki/Request-handling)
	6. [Client-side (incoming) response](https://github.com/Tekenlight/evpoco/wiki/Response-handling)
	7. TCP/IP Sockets: Operations on stream sockets are supported as part of the platform module
		1. [**platform.debug_ss_ptr(tcp_conn)**](https://github.com/Tekenlight/evpoco/wiki/Platform#platformdebug_ss_ptrtcp_conn)
	8. Websockets (The functions of this module are covered in the [platform](https://github.com/Tekenlight/evpoco/wiki/Platform) section)
		1. Websocket client
		2. Webscket server
	9. Generic utilities
2. Socket connection pool
3. TLS/SSL support (evlnetssl)
4. Crypto library (evlcrypto)
5. Postgresql interface for connections and statments (evpostgres)
6. Sqlite interface for connections and statments (evpostgres)
7. Redis interface for connections and data fetch and store (evredis)
8. SMTP Client


