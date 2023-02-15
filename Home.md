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
        1. [platform.debug_ss_ptr(tcp_conn)](https://github.com/Tekenlight/evpoco/wiki/Platform#platformdebug_ss_ptrtcp_conn)
        2. [platform.get_sock_fd(ss)](https://github.com/Tekenlight/evpoco/wiki/Platform#platformget_sock_fdss)
        3. [platform.close_tcp_connection(tcp_conn)](https://github.com/Tekenlight/evpoco/wiki/Platform#platformclose_tcp_connectiontcp_conn)
        4. [platform.get_accepted_stream_socket()](https://github.com/Tekenlight/evpoco/wiki/Platform#platformget_accepted_stream_socket)
        5. [platform.make_tcp_connection(server_address, port_num, [timeout])](https://github.com/Tekenlight/evpoco/wiki/Platform#platformmake_tcp_connectionserver_address-port_num-timeout)
        6. [platform.recv_data_from_socket(ss, buf, size, [timeout])](https://github.com/Tekenlight/evpoco/wiki/Platform#platformrecv_data_from_socketss-buf-size-timeout)
        7. [platform.send_cms_on_socket(ss, cms)](https://github.com/Tekenlight/evpoco/wiki/Platform#platformsend_cms_on_socketss-cms)
        8. [platform.send_data_on_acc_socket(ss, buf, size)](https://github.com/Tekenlight/evpoco/wiki/Platform#platformsend_data_on_acc_socketss-buf-size)
        9. [platform.send_data_on_socket(ss, buf, size)](https://github.com/Tekenlight/evpoco/wiki/Platform#platformsend_data_on_socketss-buf-size)
        10. [platform.shutdown_websocket(ss, type)](https://github.com/Tekenlight/evpoco/wiki/Platform#platformshutdown_websocketss-type)
        11. [platform.socket_active(ss)](https://github.com/Tekenlight/evpoco/wiki/Platform#platformsocket_activess)
        12. [platform.stop_tracking_conn_sock(ss)](https://github.com/Tekenlight/evpoco/wiki/Platform#platformstop_tracking_conn_sockss)
        13. [platform.track_ss_as_websocket(ss, [msg_handler])](https://github.com/Tekenlight/evpoco/wiki/Platform#platformtrack_ss_as_websocketss-msg_handler)

    8. Websockets (The functions of this module are covered in the [platform](https://github.com/Tekenlight/evpoco/wiki/Platform) section)  
        Both websocket client and websocket server are supported by this module. The module provides low level facilities to deal with web sockets, while the functionality of implementing the WEBSOCKET protocol is handled in lua by service_utils. The module "platform" exposes the following functions to handle operations on websocket  
        [platform.get_ws_recvd_msg_handler()](https://github.com/Tekenlight/evpoco/wiki/Platform#platformget_ws_recvd_msg_handler)  
        [platform.set_ws_recvd_msg_handler()](https://github.com/Tekenlight/evpoco/wiki/Platform#platformset_ws_recvd_msg_handler)  
        [platform.get_socket_upgrade_to()](https://github.com/Tekenlight/evpoco/wiki/Platform#platformget_socket_upgrade_to)  
        [platform.set_socket_upgrade_to()](https://github.com/Tekenlight/evpoco/wiki/Platform#platformset_socket_upgrade_to)  
        [platform.set_ws_recvd_msg_handler()](https://github.com/Tekenlight/evpoco/wiki/Platform#platformset_ws_recvd_msg_handler)  
        [platform.shutdown_websocket(ss, type)](https://github.com/Tekenlight/evpoco/wiki/Platform#platformshutdown_websocketss-type)  
        [platform.track_ss_as_websocket(ss, [msg_handler])](https://github.com/Tekenlight/evpoco/wiki/Platform#platformtrack_ss_as_websocketss-msg_handler)    
        [platform.websocket_active(ss)](https://github.com/Tekenlight/evpoco/wiki/Platform#platformwebsocket_activess)  
2. [Socket connection pool](https://github.com/Tekenlight/evpoco/wiki/Client-Socket-Pool)
3. [Socket connection pool repository(evpoolrepos)](https://github.com/Tekenlight/evpoco/wiki/Client-Socket-Pool-Repository)
4. [TLS/SSL support (evlnetssl)](https://github.com/Tekenlight/evpoco/wiki/TLS-SSL-support)
5. [Crypto library (evlcrypto)](https://github.com/Tekenlight/evpoco/wiki/Crypto-functions)
6. [Postgresql interface for connections and statments (evpostgres)](https://github.com/Tekenlight/evpoco/wiki/Postgresql-client)
7. [Sqlite interface for connections and statments (evsqlite)](https://github.com/Tekenlight/evpoco/wiki/Sqlite-client)
8. [Redis interface for connections and data fetch and store (evredis)](https://github.com/Tekenlight/evpoco/wiki/Redis-client)
9. [SMTP Client](https://github.com/Tekenlight/evpoco/wiki/Mail-Message-functions)  
   A module handle returned when the  interface [platform.mail\_message\_funcs](https://github.com/Tekenlight/evpoco/wiki/Platform#platformmail_message_funcs) is called  


