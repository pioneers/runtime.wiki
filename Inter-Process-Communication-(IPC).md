Programs running on a machine must be able to communicate with each other for any large and useful program. Since UNIX compartmentalizes each running program into its own [process](https://github.com/pioneers/runtime/wiki/Processes), all communication between processes (aptly called Interprocess Communication, or IPC) must go through the operating system. The operating system provides several methods of IPC, all offering their own advantages and disadvantages. A major design decision in any major software project is which type of interprocess communication to use.

The pages in this section go into several major types of interprocess communication, all of which are used somewhere in Runtime. To not repeat content, a summary will not be written here; please read the actual pages for an in-depth look at what each IPC method is and how to use it.

However, we will provide a chart here illustrating some of the key differences between the various IPC methods:

|                           | Bidirectional | Processes Must Have Parent-Child Relationship | Can Have Multiple Readers/Writers |
|---------------------------|---------------|-----------------------------------------------|-----------------------------------|
| Pipes                     | No            | Yes                                           | No                                |
| FIFO                      | No            | No                                            | Yes                               |
| Serial                    | Yes           | No                                            | No                                |
| Shared Memory             | Yes           | No                                            | Yes                               |
| Signals                   | No            | Yes                                           | N/A                               |
| Sockets (TCP)             | Yes           | No                                            | No                                |
| Sockets (UDP)             | Yes           | No                                            | Yes                               |
| Sockets (Unix; Streams)   | Yes           | No                                            | No                                |
| Sockets (Unix; Datagrams) | Yes           | No                                            | Yes                               |

(continued)

|                           | Reliable | Connection-Oriented | Use Over Network | Use Over USB | Use Within Same Machine | Has Name on File System |
|---------------------------|----------|---------------------|------------------|--------------|-------------------------|-------------------------|
| Pipes                     | Yes      | Yes                 | No               | No           | Yes                     | No                      |
| FIFOs                     | Yes      | No                  | No               | No           | Yes                     | Yes                     |
| Serial                    | No       | No                  | No               | Yes          | No                      | Yes                     |
| Shared Memory             | N/A      | N/A                 | No               | No           | Yes                     | Yes (on Linux)          |
| Signals                   | Yes      | N/A                 | No               | No           | Yes                     | No                      |
| Sockets (TCP)             | Yes      | Yes                 | Yes              | No           | Yes (using `127.0.0.1`) | No                      |
| Sockets (UDP)             | No       | No                  | Yes              | No           | Yes (using `127.0.0.1`) | No                      |
| Sockets (Unix; Streams)   | Yes      | Yes                 | No               | No           | Yes                     | Yes                     |
| Sockets (Unix; Datagrams) | Yes      | No                  | No               | No           | Yes                     | Yes                     |

Lastly, we will give a brief summary of common use cases for the various forms of IPC:
* **Signals**: These are used for processes to notify other processes that certain events have happened. They are not used for transferring any data.
* **Serial Communication**: This is used between processes on different devices that are connected by wire (or other serial kinds of serial cables; the cables that had like rounded trapezoidal plugs with many pins aligned in holes ([example](https://www.computerhope.com/jargon/s/seriport.jpg)) utilized serial communication as well). They originated with telegraph and landline technology, and essentially works by transferring raw bytes over the wire.
* **Networking**: This is used when your processes are running on separate machines and connected over the network, there is no choice but to use sockets to communicate
    * TCP optimizes for reliability
    * UDP optimizes for speed (but still slow compared to communication on the same machine; may drop or duplicate datagrams)
* **Pipes**: This is used between endpoints on the same machine to send data from one endpoint to another. If the point of your communication is just to have one endpoint dump a bunch of data somewhere for another endpoint to pick up and perform some computations on, use a pipe—with one caveat. Pipes are one of the slowest form of IPC between two endpoints on the same machine, so if you do use a pipe, it should not be for a time-critical or computationally expensive part of the system.
* **FIFOs**: This is also used between endpoints on the same machine to send data from one or more endpoints to one more other endpoints. They are very similar to pipes, with the added benefits of:
    * endpoints do not need to come from processes in a parent-child relationship
    * more than one endpoint can read, more than one endpoint can write (you might see the term "multiple-producer, multiple-consumer" in your research)
    * slightly faster than pipes
* **Unix Domain sockets**: These are used to provide two-way communication between two endpoints on the same machine. There can be more than two endpoints if datagram-based sockets are used. Unix domain sockets are generally used for the same reasons as pipes / FIFOs but if the communication needs to happen in both directions. Depending on the implementation, Unix Domain sockets can be slightly slower or slightly faster than both pipes and FIFOs.
* **Shared Memory**: These are the fastest kind of IPC available on modern Unix systems. They require some work to maintain data consistency (via semaphores) compared to the other forms of IPC. They are usually used for transferring large volumes of very structured data (data that always has the same form and doesn't have, for example, variable-length components like strings).