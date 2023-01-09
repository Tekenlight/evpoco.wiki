***platform.alloc_buffer(size)***
```
Allocates size bytes of memory. Throws exception in case of error
It is ensured that a maximum of 1GB of data is allowed to be allocated
per given lua state.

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
Return:
	None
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
Return:
	None
```

***platform.close_tcp_connection(tcp_conn)***
```
Closes the given TCP connection

Parameters:
	tcp_conn: TCP connection object acquired by platform.make_tcp_connection
Return:
	None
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
Return:
	None
```

***platform.ev_dbg_pthread_self(debug_str)***
```
Prints the thread id of the current thread, along with an optional string argument to
standard output

Parameters:
	debug_str: Optional debug string, which will be printed along with the thread id
Return:
	None
```

***platform.ev_hibernate(time_in_sec)***
```
Suspends execution of a lua thread for  time_in_sec seconds
While the lua thread is put in sleep, the underlying OS thread
will process another task

Parameters:
	time_in_sec: integer number of seconds the lua thread should sleep
Return:
	None

```

***platform.file_open()***
```
Opens a file and returns the file handle to be used for read and write operations

Parameters:
	file_name : type string, contains the filename with path which will be opened
	open_mode : mode in which the file will be opened
		"r" : Opens the file in read-only mode
		"w" : Opens the file in write mode and positions the file pointer at the begining of file
		"a" : Opens the file in append mode (reand and write and file pointer at the end)
		"r+" : Opens the file in read-write mode with pointer at the begining
		"w+" : Opens the file in read-write mode after truncating the file, if the file does not
               exist it is created
		"a+" : Opens the file in read-write mode in append mode, if the file does not exist it
               is created
Return values
	fh : file handle using which read and write operations can be achieved
	err: In case of any error during the opening process the error is returned in the second
         return parameter while fh will have null
```

***platform.get_acc_sock_to_be_closed()***
```
Gets the state variable _cl_state in Accepted socket of the platform (evluaserver)

Parameters:
	None
Return:
	cl_state: boolean, true - the socket is marked for closure, false - socket is not marked
			  for closure

```

***platform.get_accepted_stream_socket()***
```
Sets the state variable _cl_state in Accepted socket of the platform (evluaserver)

Parameters:
	cl_state: boolean, true - the socket is marked for closure, false - socket is not marked
			  for closure
Return:
	None

```

***platform.get_host_ip_address_and_port()***
```
Gets the IP address and the port number being listened to by the current evluaserver
as configured in the properties file.

Parameters:
	None
Return:
	ip_address: string
	port: string

```

***platform.get_http_request()***
```
Gets the associated request object with respect to the current request processing lua state

Parameters:
	None
Return:
	request : Request object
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

