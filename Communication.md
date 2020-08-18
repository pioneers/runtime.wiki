TL;DR for the different forms of communication

* UDP / TCP
    * Communication over the network (wifi)
    * UDP optimizes for speed
    * TCP optimizes for reliability
    * Note that UDP may drop or corrupt data packets
* Shared memory, FIFO pipes
    * Communication between processes on the same device
    * Shared memory is a small and fixed size of memory that multiple processes can access
        * Good for sending/receiving small amounts of data quickly
    * FIFO pipes is for sending/receiving data by writing/reading from a file
        * Good for sending larger amounts of data (e.g. logs)
* Serial communication
    * Communication between processes on different devices connected by a wire (e.g. Arduino and Raspberry Pi)