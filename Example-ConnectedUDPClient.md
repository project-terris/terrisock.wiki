Below demonstrates a client code using terrisock's `connect(SocketAddress *address)` method. UDP is connectionless and that is still the same even within the terrisock library. The connect method simply is a helper for code management and allows the developer to no longer need to keep track of the destination address when sending data. The developer can use the `send()` method instead of the `sendto()` method after calling connect on a destination address. Part of the connect call will also check if the connection is possible or valid, and print an error to stderr if it is not.

The example below is simply an edited version of the UDPClient.cpp used in the UDP Echo Server example

##ConnectedUDPClient.cpp
```cpp
#include <iostream>
#include <SocketAddress.h>
#include <tcp/TCPSocket.h>
#include <udp/UDPSocket.h>

using namespace std;
using namespace terrisock;

int main(){


    cout << "UDPClient.cpp - Setting Up UDP Socket" << endl;
    UDPSocket * socket = new UDPSocket();

    //a bind on the client side is necessary in order to receive data back from the server
    socket->bind(9001);

    SocketAddress * address = new SocketAddress("localhost", 8001);

    //connect to the server, storing and saving the SocketAddress
    socket->connect(address);

    cout << "UDPClient.cpp - Sending" << endl;
   //since we have connected, we can now use send
    socket->send("Hello World!");

    cout << "Sent" << endl;

    cout << "UDPClient.cpp - Now Waitng on Response" << endl;
    string * response = new string();

    //because the client already knows what the server address is, we can use recv() as we don't need
    //the source address    
    long bytesRecieved = socket->recv(response);

    cout << "Bytes Recieved: " << to_string(bytesRecieved) << endl;
    cout << "Response: >" << *response << "<" << endl;

    return 0;
}

```