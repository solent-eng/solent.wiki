# Frequently Asked Questions

## Why does this project exist? Why not use twisted or the python3 async stuff?

The novelty of solent is in its aggressive use of broadcast messaging. Some readers would know this idea as "the observer pattern".

Our experience is that broadcast messaging can be used as a fundamental building block of software, and that the results are maintainable systems that scale effortlessly. This is a contrast to point-to-point messaging traditions such as functional programming and object-oriented programming.

The foundation for a broadcast software tradition is a solid network engine. So far, that has been the project's focus. There's more coming. We do not expect the solent engine to evolve into a feature-focused system. There's room to add kind of non-network IPC. But apart from that, what is there now is feature complete.

## What is happening with the reordering of socket instructions?

You might have code that does this:
* Closes a tcp client socket
* Opens a tcp server

But in the logs, you will see messages about these actions in the opposite order. The reason for this is that some of the cleanup code for a TCP client socket is triggered at the end of each event loop.

## Why do you have spin and cog? Would it not be simpler to build functionality in the application cog?

Consider if you built a HTTP Server. You would want to write this code, and then use it in several applications. For this reason, we'd probably create spin_http_server. Then when you had an application that needed it, you would create a cog that acted as a bridge between the nearcast schema of that application and the api of the spin_http_server. If you put all the business logic in the outer cog directly you would not be able to share the code across multiple codebases.
