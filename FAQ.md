# Frequently Asked Questions

## Why does this project exist? Why not use twisted or the python3 async stuff?

The novelty of solent is in its aggressive use of broadcast messaging. Some readers would know this idea as "the observer pattern".

Our experience is that broadcast messaging can be used as a fundamental building block of software, and that the results are maintainable systems that scale effortlessly. This is a contrast to point-to-point messaging traditions such as functional programming and object-oriented programming.

The foundation for a broadcast software tradition is a concurrency engine. The primary features of this (solent.eng) are now done, there is still work to be done to improve testing functionality.

Solent is not intended to be a python library so much as a sequencer architecture, which happens to currently be written in python3. As the system scales, we may hit bottlenecks with python. From where we are now, it would be a fast port to C++ or Rust or Ada or Golang or Haskell. Whereas if we had used python asyncio that would be less clear. We'd have disappeared into the python ecosystem.

## What is happening with the reordering of socket instructions?

Here is a scenario.

There is some code that does this:
* Closes a tcp client socket
* Opens a tcp server

But then the logs talk about the client socket closing after the tcp server has been opened.

Explanation: part of the cleanup code for TCP client sockets runs late in the event loop logic. You might be concerned that this creates room for the client to squeeze packets through. Do not worry about this, it does not.

## Why do you have spin and cog? Would it not be simpler to build functionality in the application cog?

Consider if you built a HTTP Server. You would want to write this code, and then use it in several applications. For this reason, we'd probably create spin_http_server. Then when you had an application that needed it, you would create a cog that acted as a bridge between the nearcast schema of that application and the api of the spin_http_server. If you put all the business logic in the outer cog directly you would not be able to share the code across multiple codebases.
