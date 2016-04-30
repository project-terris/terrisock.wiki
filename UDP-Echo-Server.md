#UDP Echo Server
Below demonstrates simple code using terrisock to create a simple UDP echo server. This demonstrates how to send and receive data on the UDP client system, aswell as how to receive and echo back received data on the server side

##UDPClient.cpp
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

    cout << "UDPClient.cpp - Sending" << endl;
    socket->sendto("Hello World!", address);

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

##UDPServer.cpp
```cpp

#include <iostream>
#include <SocketAddress.h>
#include <tcp/TCPSocket.h>
#include <udp/UDPSocket.h>


using namespace std;
using namespace terrisock;

int main(){

    UDPSocket * server = new UDPSocket();
    server->bind(8001);

    cout << "UDPServer.cpp - Finished Bind" << endl;
    cout << "UDPServer.cpp - Hanging on recv" << endl;

    string * message = new string();
    SocketAddress * source = new SocketAddress();

    //use recvfrom() so as to be able to get the source address to know who to echo back to
    long bytesRecieved = server->recvfrom(message, source);

    cout << "UDPServer.cpp - Bytes Received: " << to_string(bytesRecieved) << endl;
    cout << "UDPServer.cpp - Mesage Received: >" << (*message) << "<" << endl;

    cout << "UDPServer.cpp - Now Responding" << endl;
    long bytesSent = server->sendto((*message), source);
    cout << "UDPServer.cpp - Bytes Sent: " << to_string(bytesSent) << endl;

    return 0;

```