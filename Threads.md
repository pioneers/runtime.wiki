# Thread Concepts

## Threads

Threads are a mechanism to seemingly make a process run more than one section of code simultaneously. Normally, in a simple program, a process will simply step through its code, one line at a time. However, if a process spawns a bunch of threads, each thread is stepping through the code as well, meaning that one process with many threads behaves like it is executing code in multiple places at once. 

Splitting code up into multiple threads is an extremely powerful tool. Here are some ways that threads are useful:

### Parallel Computation 
Suppose a process needs to run the same computational process on multiple sets of independent data (and the computation on one set of data does not affect computation on another set of data). Instead of one process chunking through the data one set of a time, have the process spawn several identical threads, one thread per set of data that you have, and have them all computing at the same time.

### Event Handling
Suppose there is some process that is supposed to respond to inputs from multiple sources in different ways. This could be multiple buttons on a user interface, or reading from multiple pipes or sockets, etc. These actions to "respond to inputs" are often called _event handlers_. Even handlers often have the same structure:
1) Wait for event to occur
2) Handle event
3) Repeat
If you have to handle multiple events, there's no easy to way to structure your program to do the "wait for event to occur" in an efficient way. Think about it, if you have two events you need to wait for, writing code like:
```
while (1) {
    // wait for first event to occur
    // handle first event
    // wait for second event to occur
    // handle second event
}
```
won't work! Suppose you're waiting for the first event, and the second event occurs (or vice versa). You're not going to get to handling that event until the event that you're waiting on occurs! This is unacceptable. Now imagine if you created a thread, one for each event that needed to be handled. All of a sudden, you can wait for all events to happen at the same time, and handle them as they come in!

### Collaboration

Threads are generally useful when reasoning about a very complex process and breaking it down into simpler tasks. Threads can "talk" to each other through shared data and communicate when to start and stop using other thread objects to synchronize their work.

## Mutexes

Mutexes, short for "Mutual Exclusion Locks", are objects that are used to ensure that pieces of shared data are only accessed by one thread at a time. 

## Conditional Variables

Conditional variables are objects that are used to "put a thread to sleep" while another thread finishes doing work. They are really useful for blocking thread execution when they're not needed until some computation has been done.

# Functions Used When Working With Threads

The most commonly used thread functions are briefly listed here for reference; for a more detailed explanation, see their corresponding `man` pages and consult the `Additional Resources` section.

## Thread Management
```
int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine) (void *), void *arg);
```
This function is used to create a thread. The first argument is a thread ID, so you basically declare a global variable of type `pthread_t` (ex. `pthread_t thread_id;`) and then you pass in the address of that variable as the first argument. You'll use this thread ID in a 

pthread_join

pthread_cancel

pthread_setcancelstate

pthread_exit

## Mutexes

pthread_mutex_init

pthread_mutex_lock

pthread_mutex_unlock

## Conditional Variables

pthread_cond_init

pthread_cond_wait

pthread_cond_signal

pthread_cond_broadcast

# Use in Runtime

## `net_handler`

## `dev_handler`

## `executor`

## `net_handler_client`

## `test.c`

# Additional Resources