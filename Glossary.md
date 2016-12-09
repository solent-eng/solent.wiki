
Cog. A block of code that manages businesss logic and sits in an orb. It it possible to manage network connections from a cog. But it is usually better to encapsulate a Spin for this. You will also find cogs that manage stuff with no relation to the network. They just interact with the cog's nearcast. Consider if we implemented a toy stock exchange in a single process. The book would not need to talk to the network directly. It could be encapsulated within a cog. (Again, though, you'd be better off making it a Spin, and then using the cog as a thin bridge between the nearcast, and the spin)

Engine. API/implementation that manages network services, an event loop, and their application callbacks. The engine class wraps up a lot of nasty Berkeley sockets API management.

Infra. The containment layer that the platform sits in, and which hosts nodes. Infra offers fixed and generic utilities like creating pid files and starting and stopping things.

Nearcast. A messaging group for cogs. Nearcasts are hosted by orbs. Cogs don't send point-to-point messages. Rather they listen to whatever they want to. When they want to communicate it, they nearcast it to the other cogs. This gets rid of the annoyance of a cog having to hold pointers for other cogs who it thinks might be interested in what it has to say.

Nid (Node ID). A uint32_t that uniquely identifies each node. These are represented in userland using a hex notation, eg: 0xc0000000.

Node. An OS process that is running an instance of the engine.

Orb. A coherent set of responsibilities that can live in an asynchronous loop. Contains cogs. Cogs talk to one another using the orb's Nearcast.

Sid (Selectable Identifier). Something is /selectable/ if it is designed to be included in the regular call to select() that happens in the engine's event loop. This concept is similar to the unix idea of a file handle. When you tell the engine to do something that opens a metasock, you get a sid back. When you tell the engine to send data on a metasock or close a metasock, you supply the sid to it. Each sid refers to an instance of the Metasock class. Hence, it does not directly reference an underlying real socket. Part of the challenge of creating eng has been wrapping up the Berkeley sockets functionality in a way that makes it easier to access and manage. Sid is one of the structures to make this possible.

Spin. A service abstraction. The outermost cogs are tied to application logic. With spins, you can write generic services (e.g. a webserver) that are available to an application without holding on to any of its business logic. You can see an example of of a spin in solent.draft.gruel_server_sandbox. Here, CogGruelServer hosts an instance of spin_gruel_server. Note that CogGruelServer.at_turn calls spin_gruel_server.at_turn. This framework uses engine analogies. Spin is a shortening of spindle (or axle). A mechanical cog can transfer force from a power source to an axle. So it is here. 