*Trick 1. Dictionary.*
_This trick is used by CoX in various places._ 

[[Character Storage]] - Look at CoX character storage description.

To send one of long values ( where long is arbitrary metric :) ), of some type T:

- Create a hashing table for values of type T.

- Insert every instance of type T into the table.

- Instead of sending actual contents, send index of the value in the hashing table.

Requires: Identical hash tables constructed on both ends (client/server)

Example: CoX costumes, each part containing several strings. Every string is put into a hash table during client/server startup.