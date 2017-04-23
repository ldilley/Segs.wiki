## List of Chatting Features

Chatting on a [[GameServer]]
* Private Tell from character A to character B (on same [[GameServer]] but should work across two [[MapServer]]s)
* Team chat among up to N individuals. ( N -> maximum team size )
* Local chat among players in a given radius on one [[MapServer]] (see also [[Scene Graph]] and [[Scene Graph Queries]])
* Broadcast chat among all players on one [[MapServer]].
* Super Group chat among up to 75 individuals in one group.
* Coalition chat among X number of Super Groups.

* Friends list to let you know when a particular character is logged on to the same [[GameServer]] as you.

### Chatting Across [[GameServer]]s

* Global Friend chat using global handle to span across two [[GameServer]]s, this feature would require a system with local/global handles.. needs thinking about.
* Global Friends list to let you know when a friend is logged on to any [[GameServer]].

Server->Client Chat message format
```cpp
enum eChatTypes
{
    CHAT_PRIVATE     = 7,
    CHAT_TEAM        = 8,
    CHAT_SuperGroup  = 9,
    CHAT_Broadcast   = 0xB,
    CHAT_Request     = 0xC,
    CHAT_Friend      = 0xD,
    CHAT_Admin       = 0xE
};

{
sendPackedBits(1,20); // CHAT_MESSAGE
sendPackedBits(10,MESSAGE_SOURCE_ENTITY_ID); // Message source
sendPackedBits(3,(eChatTypes)MESSAGE_TYPE);  // 7->private, 8->team, etc.
sendString("message contents");
}
```