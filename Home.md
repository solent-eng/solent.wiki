# Overview

Solent's central idea is we should define systems in terms of message
broadcasts. This model echoes the work of Josh Levine
(http://www.josh.com/notes/island-ecn-10th-birthday/).

You can see an example of a system defined in terms of messages in
solent.gruel.server. This is a network server which has been implemented using
the engine.

A good starting point is solent.eng.scenarios. This shows the engine being
applied to different purposes: tcp servers, tcp sockets, broadcast publishers
and listeners, and composites of these.

The solent.term package allows a developer to create a simple console that can
accept keystrokes and display a grid of characters. It targets major desktops
and unix tty, without external dependencies.


# Current focus

Building a demonstration that shows off the platform

See [[https://github.com/cratuki/solent/issues]]


# Future Directions

## concurrency

Import more broadcast systems inspired by the Island model.

## thin-client term

Create a bundle of term+gruel that can be a generic interface to applications.

## web version of the thin client

Ability to use the thin-client through a web browser, with no code installed
locally.

## touch interface version of term

Consider this: if the client could function as a touch interface or
keyboard-driven interface with no extra work required from the application
developer.

The challenge here is to flesh out a single touchable text widget, probably
something that required a modification to the definition of cgrid and keyboard
stream. (i.e. the cgrid would populate keyboard stream in response to
activity). With a single well-defined structure here, the rest becomes a
simple matter of implementation.

## oled-oriented layout

Some high-end laptops now come with an OLED screen. In this screen, black
background is achieved by unpowered pixels.

Run python -m solent.draft.oled_ui_demo to see a mock frame layout system.

