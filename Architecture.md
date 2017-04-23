= Biggest parts of SEGS = 
* [[AuthServer]] – performing authentication, and reporting errors back to the client.

* [[GameServer]] – the same role as Cryptic's [[DbServer]]/CharacterServer

* [[MapServer]] – ditto

* [[AdminServer]] – This will store sensitive data (user accounts etc.) as well as provide logging and monitoring services. Also this server is the main connection point for administrative tools.
* [[ServerManager]] - A hub of cross server communication
 
 == There are three models for our system: == 
* SPSH) Single process, single host - multi-threaded, each Server becomes a top level thread, spawning child threads when needed. All communication is done by method calls (synchronized when needed)
* MPSH) Multiple processes, single host - Servers live as different processes, and communicate through some IPC mechanism (shared memory?)
* MPMH) Multiple processes, multiple hosts - The same as above, only communication is done by TCP/IP

To generalize communication between various servers I propose:

Use a Proxy design pattern, to provide interface for every server, and provide various Singleton [[ServerManager]] classes, depending on which server communication model is in use. 

i.e.: if [[AuthServer]] has methods A,B,C, and [[AdminServer]] wants to call [[AuthServer]]'s method B then: 

* [[AdminServer]] : calls [[ServerManager]]::GetAuthServerProxy() getting auth_proxy.
* [[AdminServer]] : calls auth_proxy->B
* [[AuthServerProxy]]<ProxyType>: If current model is 
  * SPSH, this class 'routes' the call to directly [[AuthServer]] 

* MP*, call is transformed into some kind of [[ServerRequest]] package, and passed through transmission medium to the other side, where proxy receiver thread will perform necessary un-packaging, call the function, package the result and send it back to the calling proxy. ( Warning though, we mustn't forget time-outs ).
----
Generic server startup routine:
    Obtain [[ServerManager]] instance.

    ?Register a server with a [[ServerManager]].?

    call [[ReadConfiguration]]/StartLocalServers

    Read server configuration

    Run the server.