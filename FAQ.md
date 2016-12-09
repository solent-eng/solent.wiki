# Frequently Asked Questions

## Project scope

### Why does this project exist? Why not use twisted or the python3 async stuff?

The novelty of solent is about building systems from message broadcasts.

(Some readers would be familiar with the observer pattern. Consider a system that is built entirely from the observer pattern.)

Our experience is that broadcast messaging can be used as a fundamental building block of software, and that the results are maintainable systems with awesome scale. In contrast, point-to-point systems such as conventional functional programming and object-oriented programming require links between components, and this makes them brittle.

The foundation for a broadcast software tradition is a concurrency engine. The primary features of this (solent.eng) are now done, there is still work to be done to improve testing functionality.

Solent is not intended to be a python library so much as a sequencer architecture, which happens to currently be written in python3. As the system scales, we may hit bottlenecks with python. From where we are now, it would be a fast port to C or Ada or Haskell. Whereas if we had used python asyncio that would be less clear. We'd have disappeared into the ways of an existing language and its ecosystem.

### What about curio?

Callback spaghetti is uncool. Curio is a project with some momentum that has found a way to do concurrency with no callbacks by using coroutines. https://github.com/dabeaz/curio

So, curio is cool.

Solent avoids callback-spaghetti through another route: message broadcasts. (The engine does use callbacks to ping the application. But it's never necessary to chain callbacks. Hence, no spaghetti.)

This feels like the moment to reiterate the advantage of message broadcasts: it works for small apps, but scales to vast apps. You can create an app on your laptop in a single process using nearcasting. Then you can scale it out by rehousing the same logical units to a broadcast group on separate CPUs, on a host in the next rack, or in another datacentre.


## Implementation queries

### Why are things prefixed with _new?

This system is designed to be easily ported in future to a language with manual garbage collection. C is the obvious candidate. The naming is done with this in mind.

### Why do you have spin and cog? Would it not be simpler to build functionality in the application cog?

Consider if you built a HTTP Server. You would want to write this code, and then use it in several applications. For this reason, we'd probably create spin_http_server. Then when you had an application that needed it, you would create a cog that acted as a bridge between the nearcast schema of that application and the api of the spin_http_server. If you put all the business logic in the outer cog directly you would not be able to share the code across multiple codebases.

### Why does at_turn receive a variable activity?

This is part of a mechanism to stop the system running at full pace against a CPU. If you're on a laptop, that runs through your battery fast. So. Whenever we do activity in an at_turn function, we mark the activity object. This indicates that there is stuff going on. When the event loop sees that there is no activity happening, it lets the call to select() have a non-zero timeout. This mechanism prevents the CPU from spinning, whilst still keeping things responsive when there is work to be done.

If you are having trouble with activity (e.g. CPU is spinning) you can tell the engine to log activity. Use engine.debug_eloop_on().

### What is happening with the reordering of socket instructions?

Here is a scenario.

There is some code that does this:
* Closes a tcp client socket
* Opens a tcp server

But then the logs talk about the client socket closing after the tcp server has been opened.

Explanation: part of the cleanup code for TCP client sockets runs late in the event loop logic. You might be concerned that this creates room for the client to squeeze packets through. Do not worry about this, it does not.
