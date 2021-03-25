# Network Handler

The network handler's job is to communicate with Dawn and Shepherd through sockets and turn the network messages into shared memory updates.

### Structure
* `protos/` - contains the Protobuf definitions of all our network messages. These must match the corresponding definitions in Dawn/Shepherd
* `pbc_gen/` - the corresponding C code that is generated from the protobuf definitions using `protobuf-c`
* `net_handler.c` - main process file that starts the UDP connection with Dawn and accepts TCP connections and starts communication with Dawn/Shepherd
* `net_util.c` - various helper functions and constants (ex. port numbers) that are used in `net_handler`
* `tcp_conn.c` - handles the TCP connections with Dawn and Shepherd
* `udp_conn.c` - handles the UDP connection with Dawn

## Details

The communication streams can be split into two TCP connections (one with Shepherd and one with Dawn) and a UDP connection (with Dawn). For more information on TCP and UDP connections and the OS object called a socket which is used for all networking communication , see the [sockets wiki page](https://github.com/pioneers/runtime/wiki/Sockets).

### Protobufs

To use sockets effectively, both ends need to use a common, agreed-upon messaging protocol. We use the well known [Google Protobufs](https://developers.google.com/protocol-buffers/docs/proto3) to convert our data into a stream of bytes. The idea is that all communication between . Then, for each , have an API to pack/unpack the messages. Since Google doesn't provide an API for C, we use the third-party [`protobuc-c` library](https://github.com/protobuf-c/protobuf-c). Examples on how to use the library can be found in [its Github wiki](https://github.com/protobuf-c/protobuf-c/wiki). The message definitions Runtime uses are defined in `protos/`. Each message type received will correspond to a message definition `.proto` file.  To see all the message types and which client use them, see the message table below. This [net handler planning document](https://docs.google.com/document/d/1zjNx0uLRZAChGp93YjXzY4Eywus7LUQ8nDM7dXh15Z8) might also be useful.

### Message Types

The message types are enumerated in `net_util.h`. The following table list the messages that are sent/received by Runtime from Dawn and Shepherd.

|                               | `RUN_MODE` | `START_POS` | `CHALLENGE_DATA`* | `LOG` | `DEVICE_DATA` | `GAME_STATE` | `INPUTS` |
|-------------------------------|------------|-------------|-------------------|-------|---------------|--------------|----------|
| Message Type                  | `0`        | `1`         | `2`               | `3`   | `4`           | `5`          | `6`      |
| Received from Dawn (TCP)      | Yes        | Yes         | Yes               | No    | Yes           | No           | No       |
| Received from Shepherd (TCP)  | Yes        | Yes         | Yes               | No    | No            | Yes          | No       |
| Sent to Dawn (TCP)            | No         | No          | Yes               | Yes   | No            | No           | No       |
| Sent to Shepherd (TCP)        | No         | No          | Yes               | No    | No            | No           | No       |
| Received from Dawn (UDP)      | No         | No          | No                | No    | No            | No           | Yes      |
| Sent to Dawn (UDP)            | No         | No          | No                | No    | Yes           | No           | No       |

*The `CHALLENGE_DATA` message will be deprecated after the Spring 2021 competition season, because it makes more sense to have Dawn/Shepherd handle running student coding challenges, rather than sending inputs to Runtime, having Runtime run it, and Runtime sending the results back. It also reduces the complexity of Runtime's `executor`, and reduces the amount of changes that are needed to Runtime from year to year.

### TCP

TCP is a stream-based protocol, so there is no built in way to determine when a message ends. As a result, we designed a custom messaging scheme where the first byte we read will determine the message type. The next two bytes are the length of the Protobuf message. Then we read that number of bytes from the stream. We can then convert those bytes into the designated message type using `protobuf-c`. This message reading is done in a loop inside `recv_new_message` in `tcp_conn.c`. From there we can take the corresponding action.  Each message type has a corresponding action. RUN_MODE and START_POS simply update auxiliary shared memory.

### UDP

UDP is a packet-based protocol, and so we can just send/receive a packet at a time. Since the receive and send streams only contain one message type, we know that the packets we receive are only `GpState` and the packets we send are only `DevData`.  However, UDP may sometimes drop packets during the transmission. As a result, we have 2 threads: 1 to receive the gamepad data and 1 to send the device data. To know where to send the data, we first wait to receive gamepad data from the client. Then when both threads run, `recvfrom` will update the UDP client address if it ever changes. 



### Actions:
* RUN_MODE: Update the run mode in the auxiliary shared memory
* START_POS: Update the start position in the auxiliary shared memory
* CHALLENGE_DATA (receive): Send the challenge inputs to the executor and then start running coding challenges
* CHALLENGE_DATA (send): Send the challenge outputs from the executor
* DEVICE_DATA (receive): Set what device data the UDP thread sends to the client
* DEVICE_DATA (send): Send the up-to-date device data from shared memory
* LOG: Send any logging statements
* GP_STATE: Update the gamepade state in auxiliary shared memory

### Challenges

The challenge inputs and outputs are communicated with the executor using UNIX sockets. These sockets don't use the IP protocol like the other sockets, but instead some UNIX protocol. This is often called an interprocess communication (IPC) since it is a tool to talk between processes. The `net_handler` will send any challenge inputs it receives to the socket and then begins the `CHALLENGE` mode. Once the executor finished running the challenges, it will return the results as C strings in the socket. The `net_handler` will then read this and package this into a `Text` protobuf to send to the TCP client. An important thing to note is that starting the challenges and receiving its results are asynchronous and the `net_handler` will send the results whenever they are ready. 