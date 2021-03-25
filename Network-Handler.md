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

Next, we describe what data is received from Dawn/Shepherd with each of these messages, as well as what corresponding actions are taken by Runtime upon receiving messages of the given type:
* `RUN_MODE`: Sent by Dawn and Shepherd to put the robot into a specified run mode, such as `TELEOP`, `AUTO`, or `IDLE`. Runtime updates the `RUN_MODE` field in the robot description shared memory block by calling the shared memory wrapper function `robot_desc_write()`
* `START_POS`: Sent by Dawn and Shepherd to tell the robot which starting position the robot is in, perhaps so students can write different autonomous code for different starting position. This can change from year to year; current values that this can take on are generic "`LEFT`" and "`RIGHT`". Runtime updates the `START_POS` field in the robot description shared memory block by calling the shared memory wrapper function `robot_desc_write()`
* `CHALLENGE_DATA`: (_will be deprecated soon_) Sent by Dawn and Shepherd to provide inputs to the student coding challenges for Runtime's `executor` to run. Runtime sends the provided challenge inputs to `executor` through a Unix socket, which proceeds to run the coding challenges
* `DEVICE_DATA`: Sent by Dawn to specify which parameters of which devices to subscribe to. Runtime updates the subscription bitmaps in shared memory by calling the shared memory wrapper function `place_sub_request()`
* `GAME_STATE`: Sent by Shepherd to specify any game-specific states that require the robot to change its behavior when responding to student controls. The contents of this message is _heavily game-dependent_, and we expect this to be one of the parts of Runtime to change implementation each year. For spring 2021, it results in a call to the shared memory wrapper function `robot_desc_write()`, which activates some effects on the motor controls implemented by a `gamestate_filter` thread in `executor`
* `INPUTS`: Sent by Dawn to specify the state of the inputs the student is using to control the robot (either a Keyboard or a Gamepad). Runtime updates the input state by calling the shared memory wrapper function `input_write()`

Finally, we describe what data is sent to Dawn/Shepherd with each of these messages:
* `CHALLENGE_DATA`: (_will be deprecated soon_) Sent to Dawn/Shepherd when `executor` finishes running the coding challenges on the provided inputs previously sent to Runtime from Dawn/Shepherd
* `DEVICE_DATA`: Sent to Dawn at a predetermined refresh rate (currently 20 Hz) so that Dawn can update their peripherals panel with the most recent reported state of the Lowcar devices currently attached to Runtime
* `LOG`: Sent to Dawn for displaying in the Dawn console; these include Runtime errors, student code errors which generated Python tracebacks, as well as output from `print` statements in student code

### TCP

TCP is a stream-based protocol, so there is no built-in way to determine when a message ends and another begins. As a result, we used a commonly used messaging scheme to delimit the messages. Each message has has the following structure:

|              | Message Type | Size of Payload | Payload                      |
|--------------|--------------|-----------------|------------------------------|
| Size (bytes) | 1            | 2               | Determined by previous field |

The message type is the enumerated integer that corresponds to the message contained in the payload. For example, a `LOG` message will have a message type of `3`, as noted in the large table in a previous section. The size is interpreted as a two-byte unsigned integer (`uint16_t`), and specifies the size of the remainder of the message (i.e. this size does *not* include the three-byte header). Two bytes is enough, since the range of `uint16_t` goes up to 65,535, which is much larger than any message that Runtime would need to send. Finally, the payload is the packed protobuf message.

To process the messages, we read the first byte to determine the message type. We then read two more bytes to determine how many more bytes to read to obtain the full, packed protobuf message. Then, we unpack the protobuf message using the `protobuf-c` unpacking function for the message type at hand. Once we have unpacked the message, we have obtained the contents of the received message, which allows Runtime to proceed to take the action called for by the received message.

To prepare messages for sending, we essentially do the above but in reverse. We pack the message using the `protobuf-c` packing function for the message type at hand. We then construct the three-byte header consisting of the message type in its first byte and the size of the packed message as its second and third bytes, then append the header to the packed protobuf, which is then ready to be sent on the TCP connection.

### UDP

UDP is a packet-based protocol, and so we can just send/receive one packet at a time. Since the receive and send streams only contain one message type (only `DEVICE_DATA` is sent over UDP; only `INPUTS` is received over UDP), we don't need to specify the message types that are received. In other words, the payloads of the UDP packets that are sent and received do not contain the three-byte header that is necessary on the TCP connections. 

We have two threads: one to receive the input data and another to send the device data. To know where to send the device data, we first wait to receive some input data from Dawn (either Gamepad or Keyboard data). Then when both threads run, `recvfrom` will update the UDP client address if it ever changes. 

### Challenges
(_*The following section will be deprecated soon*_)

The challenge inputs and outputs are communicated with the executor using UNIX sockets. These sockets don't use the IP protocol like the other sockets, but instead some UNIX protocol. This is often called an interprocess communication (IPC) since it is a tool to talk between processes. The `net_handler` will send any challenge inputs it receives to the socket and then begins the `CHALLENGE` mode. Once the executor finished running the challenges, it will return the results as C strings in the socket. The `net_handler` will then read this and package this into a `Text` protobuf to send to the TCP client. An important thing to note is that starting the challenges and receiving its results are asynchronous and the `net_handler` will send the results whenever they are ready. 