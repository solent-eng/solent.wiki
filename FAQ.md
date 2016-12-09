# Frequently Asked Questions

## What is happening with the reordering of socket instructions?

You might have code that does this:
* Closes a tcp client socket
* Opens a tcp server

But in the logs, you will see messages about these actions in the opposite order. The reason for this is that some of the cleanup code for a TCP client socket is triggered at the end of each event loop.

