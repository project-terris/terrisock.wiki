TCPSocket.h contains the primary class for creating TCPSockets for client interfacing with the network. Currently this version only supports transmission and receiving of data through String types. Support for additional types and ability to create your own type is coming soon.

####Namespace: `terrisock`
####Include: `<tcp/TCPSocket.h>`

#Constructors

####TCPSocket()
Creates a default IP neutral TCPSocket

####TCPSocket(int version)
Creates a TCPSocket of the passed in IP version. Pass `AF_INET` to create an IPv4 socket or `AF_INET6` to create an IPv6 socket.

#Methods

####int getSocket()
Returns the socket descriptor created with the TCPSocket

####void setSocket(int socket)
Sets the socket descriptor that will be used with the TCPSocket class and the terrisock library. Note that state information is not updated with this call and can cause unpredictable effects

####void connect(SocketAddress * address)
Connect to a TCPListenerSocket running on another system located at the SocketAddress passed as a parameter

####long send(string message)
Send a string message through the socket. Returns a long containing the number of bytes that were sent

####long recv(string * message)
Receive a string message from the socket. This method will hang until a complete message is received that was either sent from another TCPSocket or a TCPListenerSocket. Returns a long containing the number of bytes that were received. Additionaly the message pointer parameter will be filled with the received message

####void shutdown()
Calls a shutdown of the TCPSocket connection. This shutdown calls the C Berkley Socket shutdown call passing the SHUT_RDRW flag which terminates all read and write activities on the socket.

####void shutdown(int how)
Calls a shutdown of the TCPSocket connection. This shutdown calls the C Berkley Socket shutdown call and passes the parameter passed flag to the method call.

####void close()
Closes the TCPSocket connection. It is recommended that the developer call shutdown before calling this method, but it is not necessary in order to terminate the connection.