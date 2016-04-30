Below demonstrates a client code using terrisock's `connect(SocketAddress *address)` method. UDP is connectionless and that is still the same even within the terrisock library. The connect method simply is a helper for code management and allows the developer to no longer need to keep track of the destination address when sending data. The developer can use the `send()` method instead of the `sendto()` method after calling connect on a destination address. Part of the connect call will also check if the connection is possible or valid, and print an error to stderr if it is not.

##ConnectedUDPClient.cpp
```cpp


```