----
_this is preliminary design_

 = Game Server =

This server provides client avatar services. And other things we still need to decipher from actual game.

 === Design ===

 ==== Main Classes ====

* [[GameServer]]: configuration, starting the thread_pool reactor, start-up/shut-down of the server,storing client objects
* [[GameServerEndpoint]]: servicing of all client connections on the given port