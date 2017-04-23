## Server Overview

TCP server:
 - Ace Acceptor creates Link object for each opened connection
 - Link object parses the incoming bytes into Events and posts them into Handler processing queue
 - Handler processes incoming Events using their source (Link) as a context storage.
 - During Event processing zero or more Events are passed to the Link
 - Link object takes incoming events, converts them into bytes and sends them over the connection.


For an example of this take a look at Projects/CoX/Servers/AuthServer

Auth server threads are distributed like this:

4 Threads are part of the Reactor ( waiting on network activity + Link queue notifications and processing )

2 Threads are dedicated to Auth handler, and are responsible for calling dispatch method whenever there are new events.


Reliable UDP server:
 - Server endpoint is created
 - each new datagram arriving is processed by handle_input method
 - datagram source IP is used to find/create the proper Link object
 - bytes are passed into the Link object
 - the Link passes the bytes into reliable udp layer (CrudP_Protocol)
 - resulting primitive packets are put in the Link's processing queue
 - Link object takes each new primitive packet, converts it into proper event (events?) and posts it (them?) to the Handler.
 - ... (the rest of processing looks very similar to TCP server.)
 - Link object takes all unacknowledged packets from reliable UDP layer and asks the server endpoint to send them.