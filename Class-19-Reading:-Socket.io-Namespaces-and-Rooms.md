# Socket.io Namespaces

## [Rooms and Namespaces](https://socket.io/docs/rooms-and-namespaces/)

Namespaces
Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.

This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels.

Default namespace
We call the default namespace / and it’s the one Socket.IO clients connect to by default, and the one the server listens to by default.

This namespace is identified by io.sockets or simply io:

## [Remote Connections](https://socket.io/docs/rooms-and-namespaces/#Sending-messages-from-the-outside-world)

There’s several ways to tackle this problem, like implementing your own channel to send messages into the process.

To facilitate this use case, we created two modules:

socket.io-redis
socket.io-emitter



## [Socket.io Emit Cheatsheet)](https://socket.io/docs/emit-cheatsheet/)

