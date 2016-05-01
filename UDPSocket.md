UDPSocket.h contains the primary class for creating UDPSocket for client and server interfacing with the network. Currently this version only supports transmission and receiving of data through String types. Support for additional types and ability to create your own type is coming soon.

####Namespace `terrisock`
####Include: `<udp/UDPSocket>`

#Constructors

####UDPSocket()
Creates a default IP neutral UDP socket

####UDPSocket(int version)
Creates a UDPSocket of the passed in IP version. Pass AF_INET to create an IPv4 socket or AF_INET6 to create an IPv6 socket.

#Methods
####int getSocket()
Returns the socket descriptor created with the TCPSocket

####void setSocket(int socket)
Sets the socket descriptor that will be used with the UDPSocket class and the terrisock library. Note that state information is not updated with this call and can cause unpredictable effects

####long sendto(string message, SocketAddress * address)
Sends the string passed message through the UDP Socket to the passed destination SocketAddress. This method returns a long containing the number of bytes sent

####long revcfrom(string * messageBuffer, SocketAddress * sourceAddress)
Receives a string from the UDP Socket. The parameter passed messageBuffer is filled with the string contents from the socket and the parameter passed sourceAddress is filled with information of the source address of where the incoming packet was received from. This method will hang until data is received

####void connect(SocketAddress * address)
Creates a _connection-oriented like_ state so that the developer can use the UDPSocket similarily to the TCPSocket class. This method simply stores the parameter passed SocketAddress and passes it to the `send()` method when it is called. connect is meant to be a helper method to allow for more variation in application architectures made by the developer

####long send(string message)
Sends the passed message into the UDP socket. This assumes that the UDPSocket has had `connect()` called on it before this call. `send()` will use this set address to send all of its message to. Not calling connect will result in the message not being sent and an error being printed to stderr. The method returns a long containing the number of bytes that were sent

####long recv(string * message)
Receives a message from the UDP socket. This method can be called when the client does not wish to know who the sender address was, or already knows who the sender is having called the `connect()` method. The method returns a long containing the number of bytes that were received. Additionally the parameter passed string pointer is filled with the received message upon the method returning. This method will hang until a message is received

####void shutdown()
Calls a shutdown of the TCPSocket connection. This shutdown calls the C Berkley Socket shutdown call passing the SHUT_RDRW flag which terminates all read and write activities on the socket.

####void shutdown(int how)
Calls a shutdown of the TCPSocket connection. This shutdown calls the C Berkley Socket shutdown call and passes the parameter passed flag to the method call.

####void close()
Closes the TCPSocket connection. It is recommended that the developer call shutdown before calling this method, but it is not necessary in order to terminate the connection.