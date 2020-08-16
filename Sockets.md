# What are Sockets?

Sockets are a very general way for two (or more, depending on the type of socket) endpoints (code that generates or consumes data) to communicate with each other in both directions (as opposed to [pipes](https://github.com/pioneers/c-runtime/wiki/Pipes-and-FIFOs), which are historically one-directional). We say "very general" because these two connections could be between endpoints within the same process, between endpoints on different processes on the same machine, or between endpoints on different processes on different machines (that are connected over some network, such as your local Wifi network or the Internet).

Generally, how sockets work is that each endpoint creates an object known as a _socket_ that it will use to communicate with. Then, depending on the type of socket (more on that later), a series of steps is taken to make the socket "visible" to the outside world (this series of steps and the meaning of being "visible" depends on the nature of the socket and which end of the connection that given socket will taken on). 

A socket is written to / read from an object known as a _socket descriptor_, which for all intents and purposes is the same as a file descriptor that you can write to and read from.

# Types of Sockets

There are three "domains" of communication that sockets can be used with: TCP, UDP, and Unix Domain sockets (or just Unix sockets). We now do a deep-dive into these three domains, which differ in substantial ways.

## TCP (Transmission Control Protocol)

As the name suggests, TCP is a protocol that controls/governs how some data is transmitted between two endpoints on a network. For a TCP-compliant connection (or just a "TCP connection"), there is a single receiver and a single sender; we say that TCP is a _connection-oriented protocol_ because messages cannot be transmitted using TCP if there does not exist a connection between two endpoints. The protocol guarantees that the data is transmitted reliably between the two endpoints, i.e. when the sender sends some data, the receiver will receive that data in the same order that it was sent, and that the receiver will not receive duplicate data. We say that TCP is a _reliable protocol_.

When data is transmitted from one endpoint to another endpoint, it can be treated as continuous stream of data. This has some significant consequences! If one endpoint sends two messages in quick succession to the other endpoint, such that the two messages are packed one after the other with no breaks in between, the receiving end will not be able tell where in the received stream the first message ends and the second message begins! In other words, TCP does not support message compartmentalization, or that TCP does not include message delimiters. When we use TCP for communication, we must be sure to deal with this problem, especially when our messages are of variable length. The two sides must agree on how to communicate the length of incoming messages to each other. Two common ways to do this are: 
* Agreeing on a specified delimiter sequence that marks the location where one message ends and another begins
* Explicitly sending the length, in bytes, of the incoming message prior to sending the message so that the receiver knows how many bytes to read from the socket to obtain the entire message.

When a socket is going to be used to make a TCP connection, it is declared as a stream socket (because of the stream nature of TCP communication) with the constant `SOCK_STREAM`. The sequence of steps needed to establish a connection between two TCP sockets starts with one socket _connecting_ to another socket, which is running on a machine with a known _address_ and is _bound_ to a specific _port_. The address of the machine is (in Runtime and in PiE in general) an IPv4 (Internet Protocol, version 4) address, something like `192.168.0.24`. The endpoint that is issuing the connection request is usually called the _client_, and the endpoint that is receiving the connection request is usually called the _server_. When the server _accepts_ an incoming connection request from the client, a TCP connection has now been formed between the two endpoints, and writing data from one endpoint results in that data being made available to the other endpoint to read. Fantastic!

Recall that the sockets API is meant to be used between any two endpoints; the endpoints could be within the same process, in different processes on the same machine, or on different machines. The way this is accomplished is with this IPv4 (sometimes abbreviated as just IP) address. On a local network, all of the machines can be accessed by the special IP address `192.168.0.*`. For example, all of the devices connected to your Wi-Fi network at home (which is a local network), are all assigned IP addresses that are `192.168.0.*`. Publicly, on the internet, every device connected to the internet also has another IP address. In PiE, since the computers running Shepherd, Dawn, and Runtime (the Raspberry Pis) are all connected to the same local network, we use `192.168.0.*` to communicate with Shepherd and Dawn in production. However, for endpoints on the same machine, there is another special IP address: `127.0.0.1` (a.k.a. "localhost" or "loopback address") which always points back to the device a process is running on. On my laptop, `127.0.0.1` points to my laptop; on your laptop, `127.0.0.1` points to your laptop, etc. This is how we test Runtime (and, generally, how processes on the same machine can communicate with each other through the sockets API). By telling `net_handler` to send all of its output to various ports on the `127.0.0.1` address, we can capture all of its output locally on the Raspberry Pi without needing to connect the real Shepherd or the real Dawn over a network to the Raspberry Pi.

## UDP (User Datagram Protocol)



## Unix Domain Sockets

# Functions Used When Working With Sockets

The socket API is complex and has a lot of subtleties. 

socket

connect

accept

listen

bind

sendto

recvfrom

ip_addr

htons

htonl

# Use in Runtime

`net_handler`

`executor`

`net_handler_client`

`dev_handler_client`

# Additional Resources

