# What are Files?

We all know what a file is. We create files when we write code, when we download things from the Internet, when we make creative projects, when we import photos from cameras or phones. But if you think about it, all a file is it's just someplace on your computer that data can be stored, to be processed at a later time. That's all it is. And not only that, but every file is accessed as simply a sequence of bytes; it is written to as a series of bytes, and read as a series of bytes.

We define the four fundamental operations that a program can do with a file: opening, reading, writing, and closing. These operations should be relatively self-explanatory.

The genius of the Unix operating system (and all of its various incarnations: Linux, MacOS Darwin, BSD, Solaris, etc.) is that it tries to abstract away **all** inputs to a program and **all** outputs from a program as files, even when these files are not necessarily what we would think of as files. This is to make programming in Unix easier to understand and learn; with this ubiquitous interface for programs inputting and outputting information, the programmer need only learn the behavior of these four functions once and can apply it to all other types of input and output.

# Two Representations Of Files

As mentioned previously, files are essentially just locations where a process can read input or receive output in the form of bytes. However, a process can have multiple files open at the same time, which illustrates the need for some sort of "ID" for each open file. That's where file descriptors come in. File descriptors are non-negative integers that are used to refer to a specific open file. Additionally, these descriptors "remember" the location of last access, i.e. if a program calls `read()` successively, starting from the beginning of a file, each `read()` will pick up where the previous one left off, never returning the same data twice. File descriptors are how files are represented internally in the operating system.

However, the C standard library provides the header `stdio.h`, short for "standard input/output". This library is a wrapper around the file handling done with file descriptors. This library is faster and provides more convenient functionality for reading and writing to files (more on that later). Instead of file descriptors, we now work with _file pointers_, which have a type of pointer to `FILE` (`FILE *`). All of the functions that use file pointers have an initial letter `f` in front of the name (ex. `fread()`, `fwrite()`).

There are also functions that allow the program to essentially convert a file descriptor into a file pointer and vice versa.

Next, we dive into the differences between these two representations: file pointers vs. file descriptors.

# Input/Output Bufferring

In one sentence, the major difference between file pointers and file descriptors is that input/output done with file pointers is _buffered_, while input/output done with file descriptors is _unbuffered_.

What this means is that 

# The Special File Descriptors

0, 1, 2

# Functions Used When Working With Files

## Basic Functions

### The `open()` and `fopen()` Functions


### The `read()` and `fread()` Functions

### The `write()` and `fwrite()` Functions

### The `close()` and `fclose()` Functions

## Additional Standard Library Functions

### The `fgets()` Function

### The `lseek()` Function

## Conversion Functions

### The `fdopen()` Function

### The `fileno()` Function

## File Descriptor Duplication

### The `dup()` Function

### The `dup2()` Function

# Unix I/O And Relationship With File Descriptors

Meaning of EOF

# Event-Triggered Actions (`select()`)


# Use in Runtime

# Additional resources