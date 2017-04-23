Those are essential functions for standalone administration tool collected at: http://segs.nemerle.eu/forumz/viewtopic.php?f=12&t=25&st=0&sk=t&sd=a&start=20#p158
 1. Ability to change the server name
 2. Save servers current state.
 3. Safely close the server.
 4. Add/Modify account information - User name, Password, Gm status, delete/create characters and etc.
 5. Ban/Unban IPs.
 6. Message of the day - "Welcome to the SEGS, we kick ass!" is something that could greet all players as they login :)
 7. Set XP/Influence rewards rates.
 8. Kick/Ban from within game.
 9. Changing Entity's attributes (current/max)
----
*Design/thoughts concerning implementation of these features.*

* -> We will need: a gui: [[AdminToolsGuiDesign]], network/code interface: [[AdminServerToolInterface]]

1. -> Server names are stored client side.. nothing can be done serverside to change that.

2. -> This function will be needed when we have dynamic state held in the map/game servers. For now everything we'd need to store is backed up in the DB.

3. ->

4. -> We will have to produce valid password hashes here.

5. -> Some placeholder implementation for handling things like that are present in the code.

6. -> Might be problematic as for ow we only know how to send an error message, that will kick user back to login prompt.. not very MOTD'y :)

7. -> That will need lots of game infrastructure to be in-place before implementation.