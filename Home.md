# Overview

Solent's central idea is we should define systems in terms of message broadcasts. The idea is derived from Josh Levine's Island system (http://www.josh.com/notes/island-ecn-10th-birthday/). He wrote of it, "The fault tolerance came from the fact there were always (at least) two copies of this program in different places on physically separate networks. If one machine (or network, or data center) died, you'd just promote the other one and everything would continue on from where it left off. I am a big fan of this shared-nothing strategy and am shocked at how many systems in the world say they are fault tolerant when they really are just moving the single point of failure somewhere else.".

We're working towards this model of message-driven systems.

The first step has been to build a concurrency engine. This is done. A good starting point for understanding this: solent.eng.scenarios. Here you can see the engine being used to meet a vartiety of needs: tcp servers, tcp sockets, broadcast publishers and listeners, and composites of these.

You can see an example of a system defined in terms of messages in gruel_server_sandbox.py (in solent/draft). This is a network server which has been implemented using the engine.

The solent.term package allows a developer to create a simple console that can accept keystrokes and display a grid of characters. It targets major desktops and unix tty, without external dependencies.

# Codebase

https://github.com/cratuki/solent

# Current focus

Building a demonstration that shows off the platform


# Coming

## Gruel

Generic client-server protocol. Will fill a similar role to SOUP (https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/soupbintcp.pdf) but be properly bidirectional, simpler and useful for a broader range of tasks.

## Terminal

Thick client. Allow nearcast-driven applications to show a functional terminal.

Thin-client. Create a bundle of term+gruel that can be a generic interface to applications.

Web version of the terminal: ability to use the thin-client through a web browser, with no code installed
locally.

Touch version of the terminal. The challenge here is to flesh out a single touchable text widget, probably something that required a modification to the definition of cgrid and keyboard stream. (i.e. the cgrid would populate keyboard stream in response to activity). With a single well-defined structure here, the rest becomes a simple matter of implementation.

Oled layout Some high-end laptops now come with an OLED screen. In this screen, black background is achieved by unpowered pixels. Run python -m solent.draft.oled_ui_demo to see a mock frame layout system.

Game to show off sophistication in a small (message-driven) codebase.

## Sequencer

Release the sequencer. This will allows message-driven applications to be run in multiple processes.

## Infra

Easile roll stuff out to cloud hosts. This will allows message-driven applications to be run in multiple processes.

By this point, you can go from nothing to a live altcoin exchange in an afternoon.

## More spins

Webserver, FIX server, FIX client, Interface Script server, Message Report server.

## Speed

Compare cpython vs pypy.

Profile codebase. C ports of key modules (think of pickle and cPickle).
