
How to read files in Go
How to close the data channel from other go routine
Use client when sending multiple requests concurrently to reutilize a pool
Chan chan error usage
When using for-select pattern, it is not needed to use sync.WaitGroup to wait() for all go routines to complete
Worker pool pattern
- Put the buffer of the channel to hold the tasks to the max number of tasks that will be
    - If I am sending 1000 requests to a web page, put the tasks channel’s buffer to 1000

- Remember that when reading a channel, it returns a second value (ok) that indicates if the value read is a default value coming from a closed channel.
- Remember that for-range loop over a channel will exit until the channel is closed.
    - If the channel is already closed when starting to read, it will just read all of the remaining content.
        * When a channel is closed, you can still read data from it if there is data available in the channel.
    - For-range loop does not returns second value “ok” to recognize if value read is the default value of a closed channel.


- Don’t use defer inside an infinite loop
    * Why It's Problematic
    * Memory and Resource Leaks:
        * Each defer statement adds a function call to the stack, which is only executed when the surrounding function returns. In an infinite loop, these deferred calls will never execute unless the loop exits, leading to a buildup of deferred calls in memory.
    * Performance Overhead:
        * Deferring a function call inside a loop incurs a small performance cost because Go has to manage the deferred stack. In an infinite loop, this cost can accumulate unnecessarily.
    * Unintended Behavior:
        * If the loop runs indefinitely or for a long time, the deferred calls will never execute, which can lead to resource leaks (e.g., unclosed files, unfreed memory, etc.).


If you are using an http client, is good practice to close idle connections when its usage is finished:
- defer client.CloseIdleConnections()


Usage of gocounterfeiter stubs in order to modify default behavior of the faked method when it is called

When a channel is closed by the sender, and you can receive the ok boolean variable when reading from the channel, the channel will send the variable default value (empty string for strings, 0 for ints, false for booleans, etc…). If that happens, you will always have something in the channel to be read, so if using select statement, select will never block after that, since there is something to read in the channel.
- So you can set the channel to nil when you are sure nothing else will be writing to it, to indicate that no more reads are needed.

- Don’t put Context in structs!!!!
- Defer cancel() function when you use it in a handler
- When ctx.Done(), return in your data channel or error channel the ctx.Error()
