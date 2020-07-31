This page will attempt to explain the motivation behind the logger, the expected behavior of the logger, and how it works.

# Motivation

There are several reasons why having a logger is important.

1. In general, in any software project, it's a good idea to have some sort of record of the events that happened, which is why logs are useful. 
2. Not all print statements are created equal. Some print statements are only useful for finding bugs, others are extremely important and notify the user that something terrible happened and the system is about to crash. You can imagine that, when a piece of software is deployed, debugging logs shouldn't be made visible to the user, but fatal crash logs should be made visible to the user! An organized way of emitting these log statements can help do that.
3. When Runtime is running, there is literally no way for us to tell what's going on if we don't have a logger and are just connected to Runtime through Dawn. We don't have a screen attached to the Raspberry Pi unless we `ssh` into the computer, so we can't see logs. Additionally, in production, Runtime isn't attached to a terminal while running (it's a `systemd` service running in the background, basically), so even if we do `printf` in our code, it wouldn't appear on any screen even if we `ssh` into it. Allowing the logger to emit logs over the network to Dawn for us view in the Dawn console is an absolutely critical feature for us to debug student robots efficiently.

# Expected Behavior

The logger is a tool that allows any process within Runtime to submit log messages which are then emitted on standard out (the terminal), to a file, over the network to Dawn, or some combination of the three. 

The logger supports five different log levels, which are, in order of least critical to most critical: `DEBUG`, `INFO`, `WARN`, `ERROR`, and `FATAL`. Information about how to choose which of these levels to use for a given log message can be found in the style guide `docs/style_guide.c`. The logger needs to be able to let only logs submitted at or above the level specified for the given output locations to be emitted to that output location. 

Finally, changing the settings for the logger should be fast. You shouldn't have to recompile all of Runtime just to get the logger to run with different output settings. So, there is a configuration file that is parsed by the logger when a process starts that configures the settings dynamically. This means that all you need to do in order to change the output settings is to edit `logger.config`, save it, and restart Runtime.

For an explanation of the different settings in `logger.config`, see the comments in that file itself.

# Relevant Files

* `logger.h`: the (very simple) interface presented to the other Runtime processes for using the logger
* `logger.c`: the implementation of the logger interface
* `logger.config`: the configuration file for configuring the output settings in the 

# Detailed Explanation

## Reading the Config File

All of the logic described below is contained in the function `read_config_file()` in `logger.c`.

The first step is we need to find the `logger.config` file in the file system. The absolute path of the `logger.config` file is different for each system (for example, on my computer, the path is `/Users/ben/Desktop/My\ desktop\ files/Berkeley/Misc/c-runtime/logger/logger.config` but on the Raspberry Pi it's `/home/pi/c-runtime/logger/logger.config`), which makes it annoying to have to change the path each time you test Runtime on a different system. 

Instead, we construct the relative path of the config file, which we know will be in the same directory as `logger.c` (the file that is trying to find the config file). We use the special macro `__FILE__` to obtain the absolute path of `logger.c`, which, on the Raspberry Pi, is `/home/pi/c-runtime/logger/logger.c`. Then, we find the location of the last `/` in that path and append `logger.config` to the string starting at that location, to get the path of the configuration file.

The rest of the function first opens the configuration file, then reads its contents line by line, skipping comment lines and blank lines, until it has parsed all seven of the configuration settings and finished setting the appropriate global variables. It sets the variable `OUTPUTS`, which is a bitmask representing which of the three output locations logs will be emitted. It sets the three output levels `stdout_level`, `file_level`, and `network_level`, which set the minimum levels of logs that will be emitted to standard out, a log file, or the network, respectively. Finally, it sets the absolute path of the log file, which will be the location that logs will be written to on the file system if the user has enabled logging to a file.

## The `PYTHON` Log Level

This level is not one of the standard log levels because this level is used for one and only one very specific purpose: printing Python tracebacks if and when student code errors. All the other logs contain a header that shows the log level, the process that generated that log, and the timestamp of the log. We don't want this header when printing Python tracebacks; we want the traceback to appear exactly as it would appear in the Python interpreter. That's why we needed a sixth "secret" level in the logger. This level was put in between `WARN` and `ERROR` in order to make it appear over the network to students (set to `INFO` in production) and also appear in the log file (set to `WARN` in production). But since failing student code should not cause Runtime to error, the `PYTHON` level is below `ERROR`.

## Emitting a Log Message (`log_printf`)

All of the logic described below is contained in the function `log_printf` used to generate the log message emitted to the desired outputs.

First, the input format string argument `char *format` is parsed using `va_start`, `vsprintf`, and `va_end` to generate the formatted message string, which is stored in the variable `msg`. Then, if the log level is `PYTHON`, the `msg` string is copied verbatim into the `final_msg` string with no additional additions or modifications. Otherwise, the log message header is generated. First, we get the current system time as a formatted clock time, and then convert that into a string called `time_str`. Finally, all of the parts of the message are put into the `final_msg` string one after the other:
```
<log_level_string> @ <process_string> <time_string> <msg_string>\n
```

Finally, we have the string that needs to be output contained in the string `final_msg`. The rest of the function is relatively straightforward:

1. If the user has specified logs are to be emitted to standard out and the level of this log is higher than the level specified for standard out, then print `final_msg` to standard output using `printf`.
2. If the user has specified logs are to be emitted to a file and the level of this log is higher than the level specified for the log file, then print `final_msg` to the file using `fprintf`.
3. If the user has specified logs are to be emitted to the network and the level of this log is higher than the level specified for the network, then write `final_msg` to the FIFO pipe connected to `net_handler` using `writen` (defined in `runtime_util`), to be read and processed when a connection with Dawn is made. 

## The Log FIFO

A FIFO (short for "First-In-First-Out") pipe is essentially a file that can be used for communication between two processes and that is not meant for retaining long-term information. The writer(s) write to this file, and they are inserted into the "write end" of the pipe in the order that the messages were written. The reader(s) read from this file, and the order that the readers pull out messages from the file is in the order that the messages were written to the file by the writers (hence, "First-In-First-Out" pipe). Once a reader has pulled that message out of the file, it is no longer available from the file; the only copy of that message is the copy the reader just obtained by reading from the pipe. That is what is meant by the file "is not meant for retaining long-term information" because the information in that file is only saved within the file before the reader reads it out of the pipe.

The logger uses a FIFO pipe to facilitate logging to the network. Every process that initializes the logger becomes a writer to the log FIFO (whose file path is defined is `logger.h`). The only reader of the FIFO is the network handler thread that is taking care of the connection between Runtime and Dawn, since all logs output over the network are sent to Dawn by that thread.

Normally, when FIFOs are used for processes to communicate with each other, it is useful for each process to open the pipe, one for reading and one for writing, and whichever process gets there first, it blocks until the other process gets there and then they establish the connection together. This is not the case for us, however. Since the thread that handles the connection between Runtime and Dawn is only started when Dawn connects to us, the read end of the pipe is not going to be open until Dawn connects. That means that each process that is setting the logger would be blocked on Dawn connecting before proceeding with the setup (and Dawn would never be able to connect, since `net_handler` itself also initializes the logger! We would have a deadlock). That's very bad! So when each process initializes the logger, we make sure to open the FIFO pipe with the flags `O_WRONLY | O_NONBLOCK`, to specify that we want to be able to only write to the FIFO pipe, and the writes will be performed in a nonblocking manner, allowing the setup to continue without blocking on the read end being opened.

The first process to initialize the logger will call `mkfifo` to make the FIFO pipe at the defined location. That will be go swimmingly. The next process, however, will also try to call `mkfifo` at the exact same defined location! This will error, because you cannot create two FIFO pipes with the same name. But since we don't know which process creates the FIFO pipe first, we have to keep the call to `mkfifo` in the `logger_init` function, we just have to ignore the error that `mkfifo` returns when called on a FIFO pipe that already exists (`EEXIST`).

After making the FIFO, we then try to open the FIFO. Since we call `open` with `O_NONBLOCK`, that call will return immediately and error with error number `ENXIO` if the Dawn hasn't connected yet and there is no read end of the pipe yet. That's fine and normal, so we also ignore this error from `open` if it occurs.

Afterwards, each time a process attempts to the log to the network, the same two steps are performed:
1) Try to make the FIFO; if it errors because it already exists, don't log anything and move on
2) Try to open the FIFO; it it errors because Dawn hasn't connected yet, don't log anything and move on

One Dawn connects, that second step will finally succeed and the FIFO will be able to be written to. At this point, we set the global variable `fifo_up` to 1, indicating that the FIFO is up and ready to accept information, and from then on each process will be sending logs to Dawn.

If Dawn disconnects, the thread handling the connection will be canceled and the read end of the pipe closed. When other processes try to write to that pipe, the operating system will raise a signal, `SIGPIPE`, indicating that the process attempted to write to a pipe with no readers. This is fine in our case; we know that this situation can happen. To deal with it, we install a signal handler when we initialize the logger to prepare for this exact situation, and it is called when `SIGPIPE` is generated. All the signal handler does is set `fifo_up` back to 0, indicating that the FIFO is not open for writing any more and logs to the network need to begin trying to make and open the FIFO pipe again.

Below is a state machine diagram detailing how the log FIFO moves from one state to the next. If the log FIFO is down (`fifo_up = 0`), we try to create it and open it when we call `logger_init` or `log_printf` when network logging is desired. If the log FIFO is up (`fifo_up = 1`), we write to it whenever we call `log_printf`, until the read ends are closed, a `SIGPIPE` is generated, and we return back to the initial state.

![Log-FIFO-State-Machine](https://github.com/pioneers/c-runtime/blob/docs_issue_68/docs/Log-FIFO-State-Machine.png)

# Potential Shortcomings

One small pitfall that the logger has right now is that there is no synchronization between processes to ensure that only one log is emitted at a time. If two processes happen to emit one log each at the exact same time, and the operating system performs a context switch at an unfortunate time, it is possible for logs to get duplicated, interleaved, or even dropped. 

However, this is much less likely to happen between processes and much more likely to happen with multiple threads in the same process. There **is** protection against multiple threads writing logs at the same time, with the `pthread_mutex` lock around the entire log generation process. If we wanted protection between processes, we could replace that pthread mutex lock with a semaphore instead, but that would a require a setup similar to shared memory to create and unlink the semaphore on starting and terminating Runtime. This was deemed unnecessary since under normal operation, the logger should only be emitting logs at most once or twice per second. If there are a ton of logs coming out at once, it will be from student code running in `executor` and not from any other process, so the chances of interference between different processes is small.