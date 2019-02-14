# Classes:
## Uplink
Probably the most important class, this controls the top-level protocol and all types of uplink classes should inherit this class.  It allows raw data transfer and pings with direct connections.

## SocketUplink
Uplink class which controls an uplink over a TCP socket.  This socket can be the client or server side of a TCP connection.

## NeonetServer
A server which allows connections over NeoNet.  This is an abstract class which allows the easy construction of NeoNet servers.  There is an abstract handler function which gets the Uplink to the client.

## IdleServer
This is a NeonetServer just for testing purposes.  It can take one client at a time and throws away all data sent to it, but will respond to pings across the connection and will ping the connection to verify it is still established.