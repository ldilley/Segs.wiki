 = Current [[AuthServer]] thoughts =

 == [[AuthServer]] use-case scenarios ==

1. Server comes on-line

2. Server is shut down

3. Client authenticates

4. [[AdminServer]] tells to send an error message to a given client.


 == [[AuthServer]] design ==

### [[AuthServer]] main classes


*AuthServer*: configuration, starting the thread_pool reactor, start-up/shut-down of the server

*AuthServerTP*: each instance represents a connection servicing thread

*ClientAcceptor*: handles accepting new client connections

*AuthClientService*: handles events of a client connection, instantiates [[ClientConnection]] object and calls it's callbacks

*ClientConnection*: stores all the information known about given client connection, also provides methods for runtime protocol change (currently useful only for client-side use)

*IAuthProtocol*: abstract class representing interface to all known Authorization protocols.

*AuthSerializer*: this class is mixed in concrete [[AuthProtocol]] class, providing methods for Packet->GrowingBuffer,GrowingBuffer->Packet transformations.

*AuthFSM_Default*: this is a Finite State Machine implementing current server-side authentication protocol. This class is also mixed in the [[AuthProtocol]], allowing us to simply change protocol implementation details


### Use case scenarios represented as sequence diagrams of main classes

 _To be completed..._
