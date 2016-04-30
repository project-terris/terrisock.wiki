SocketOptions is a static helper class that allows developers to get and set socket settings for the terrisock library. Developers can view and change almost all features available with the C `setsockopt()` and `getsockopt()` system calls, but in a cleaner, object-oriented manner.

#Available Methods
The currently available static methods for setting socket options are as follows:

```cpp
        static bool setAddressReusable(Socket * socket);
        static bool getReuseAddressState(Socket * socket);

        static bool setPortReusable(Socket * socket);
        static bool getReusePortState(Socket * socket);

        static bool setOutOfBandDataInline(Socket * socket);
        static bool getOutOfBandDataInlineState(Socket * socket);

        static bool setReceiveBufferSize(Socket * socket, int size);
        static int getReceiveBufferSize(Socket * socket);

        static bool setSendBufferSize(Socket * socket, int size);
        static int getSendBufferSize(Socket * socket);

        static bool setReceiveLowWaterMark(Socket * socket, int size);
        static int getReceiveLowWaterMark(Socket * socket);

        static bool setSendLowWaterMark(Socket * socket, int size);
        static int getSendLowWaterMark(Socket * socket);
```
Each method that sets a value returns a boolean. This value represents whether applying the passed in setting was possible as certain settings such as the send and receive low water mark can only be set on certain systems

Each method that gets a value returns the represented set value, or 0 on failure. If getting a setting fails, an error message will also be printed to stderr.

#Implementation
An example of setting the `SocketOptions::setAddressReusable()` method to true could look like this:
```cpp

#include <SocketOptions.h>
#include <tcp/TCPSocket.h>

using namespace terrisock;

int main(){

    TCPSocket * socket = new TCPSocket();

    if(!SocketOptions::setAddressReusable(socket)){
        cerr << "Failed To Set The Socket To Reusable" << endl;
        return 1;
    }

    //continue assuming the setting has been successfully applied...

    return 0;
}

```