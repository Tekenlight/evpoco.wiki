***platform.alloc_buffer(size)***
```
Allocates size bytes of memory. Throws exception in case of error
Parameters:
	size : integer, requested size of memory

Return:
	buf: Pointer to allocated buffer
```

***platform.async_run_lua_script(...);***
```
Runs a mentioned lua script asynchronously, with the inputs provided as string arguments
to the function

The function does not return, any exception has to be managed within the script

Paramters: 
	Variable number of arguments, with atlease 1
	The first string parameter is the lua script to run
	Rest of the parametes are arguments to the script
```


***platform.async_run_lua_script_singleton(...);***
```
Similar to platform.async_run_lua_script, except that it is ensured that a single instance
of the given script is running, i.e. if an already existing instance of the script is
currently running, another instance will not be started.
```

***platform.close_http_connection(http_session)***
```
Closes the session objects and the associated TCP connection

Parameters:
	http_session: Session object acquired by platform.make_http_connection
```

***platform.close_tcp_connection(tcp_conn)***
```
Closes the given TCP connection

Parameters:
	tcp_conn: TCP connection object acquired by platform.make_tcp_connection
```

***platform.debug_ss_ptr(tcp_conn)***
```
Prints details pertaining to TCP connection to standard output
Information printed are
	pointer to lua state,
	file descriptor of the scoket,
	if the socket fd is live

Parameters:
	tcp_conn: Socket connection pointer
```

***platform.ev_dbg_pthread_self(debug_str)***
```
Prints the thread id of the current thread, along with an optional string argument to
standard output

Parameters:
	debug_str: Optional debug string, which will be printed along with the thread id
```

***platform.ev_hibernate(time_in_sec)***
```
```

***platform.file_open()***
```
```

***platform.get_acc_sock_to_be_closed()***
```
```

***platform.get_accepted_stream_socket()***
```
```

***platform.get_host_ip_address_and_port()***
```
```

***platform.get_http_request()***
```
```

***platform.get_http_response()***
```
```

***platform.get_lua_state()***
```
```

***platform.get_sock_fd()***
```
```

***platform.get_socket_upgrade_to()***
```
```

***platform.get_ws_recvd_msg_handler()***
```
```

***platform.mail_message_funcs()***
```
```

***platform.make_http_connection()***
```
```

***platform.make_tcp_connection()***
```
```

***platform.nb_make_http_connection()***
```
```

***platform.new_request()***
```
```

***platform.properties_funcs()***
```
```

***platform.receive_http_response()***
```
```

***platform.recv_data_from_socket()***
```
```

***platform.resolve_host_address()***
```
```

***platform.send_cms_on_socket()***
```
```

***platform.send_data_on_acc_socket()***
```
```

***platform.send_data_on_socket()***
```
```

***platform.send_request_body()***
```
```

***platform.send_request_header()***
```
```

***platform.set_acc_sock_to_be_closed()***
```
```

***platform.set_socket_upgrade_to()***
```
```

***platform.set_ws_recvd_msg_handler()***
```
```

***platform.shutdown_websocket()***
```
```

***platform.socket_active()***
```
```

***platform.stop_taking_requests()***
```
```

***platform.stop_tracking_conn_sock()***
```
```

***platform.subscribe_to_http_response()***
```
```

***platform.task_return_value()***
```
```

***platform.track_ss_as_websocket()***
```
```

***platform.wait()***
```
```

***platform.websocket_active()***
```
```

