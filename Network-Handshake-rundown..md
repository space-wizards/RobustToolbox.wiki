This is from Acruid quickly running down how the network connection sequence works.

```
ok, so
1. the client calls BaseClient.ConnectToServer, some lidgren magic happens
2. Server NetManager.HandleConnected is called by lidgren, this sends all the NetMsg string table so the client knows the IDs of server messages
3. when the client receives the string table, the OnConnected callback registered at NetManager.Initialize() line 110
4. NetManager.Onconnected event is raised on client, BaseClient.OnConnected is called
5. MsgServerInfoReq is sent from BaseClient, received by SV PlayerManager
6. SV PlayerManager sends MsgServerInfo back to client
7. BaseClient.HandleServerInfo receives that message, takes the info and starts up the client PlayerManager
8. CL PlayerManager.Startup sends a message requesting the player list from the server, it is received by SV PlayerManager.HandlePlayerListReq