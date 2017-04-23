Best possible case:

Interface is a part of static/dynamic library that can be used by anyone needing an admin tool.

Additional credit: create Swig wrapper for embedding admin tools in script languages and therefore providing access to admin interface from www pages.

Simple admin session from the tool POV should look something like:


```cpp
if(!Connect(AdminServerIp,AdminServerPort))
  raise new [[SegsException]]("Connecting admin server failed");
[[AddUser]](login,pass,other_account_data_here...);
[[GetSystemStatus]]();
[[GetUserInfo]](login);
[[BanUser]](user_id);
...
...
Disconnect();
```