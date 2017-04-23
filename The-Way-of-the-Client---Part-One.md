* Client connects to the [[AuthServer]].
* [[AuthServer]] sends auth protocol version to the client.
* Client sends login and a password to the server.
  * [[AuthServer]] tries to retrieve/fill a [[AuthClient]] instance with all relevant data based on that login.
  * If this fails, a new client account with this login is created. _this will be removed when "account tools":/issues/show/5 are finished_
  * If client account is blocked appropriate packet is sent to the client.
  * If [[AuthServer]] finds out that given client is already logged in, it asks it's current host(GameServer)[[br]]to kick that client out if it didn't respond in a set amount of time (this speeds up client reconnection), and a packet is sent back (“Client already logged in”)
  * Server informs the client of successful login.

* Client asks the server about available [[GameServers]]
* [[AuthServer]] asks [[ServerManager]] for game server list, appropriate packet is sent to the client.
* Client sends an index of selected [[GameServer]].
* [[AuthServer]] informs [[GameServer]] to expect given Client ( it's id, ip, and access level), in return [[GameServer]] informs [[AuthServer]] about this Client's _”serial number”_ in it's client cache. _Also there is another serial number (cookie) that isn't set at this time to anything specific_.
----
* Client connects to the [[GameServer]], sends SERVER_UPDATE packet.
* [[GameServer]] verifies that this client is expected/logged in.
  * If it isn't an error is sent to the client.
  * If the client is an expected one, it receives packets containing it's "*current characters*":/issues/show/17
* At this point, client can either [[ClientScenario1CharacterCreation|Create a new character]], select a character and hit enter game, or remove existing character.