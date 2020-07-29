# Protobufs

(Copied directly from README as of now)

The brief explanation of how it works is this: the user defines the structure of a message in "protobuf language", and saves it as a `.proto` file. Google's protobuf compiler will then take that `.proto` file and generate code that can be used in a desired target language to serialize and deserialize ("pack" and "unpack" in the language of protobufs) messages of that type. 
    * `proto3` [language documentation](https://developers.google.com/protocol-buffers/docs/proto3)
	* `protobuf` [Github](https://github.com/protocolbuffers/protobuf)
	* `protobuf-c` [Github](https://github.com/protobuf-c/protobuf-c)