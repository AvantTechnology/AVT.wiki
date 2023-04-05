![image](https://user-images.githubusercontent.com/43618984/228600141-dbec70ac-98e5-4be3-847f-8e3d8709ac27.png)

## Add Clients Window
This window is used to remove and add clients to the session by checking/unchecking the checkbox on the right side of each client.

Each client is represented by a [[Client Display]] object.

By default, clients that are currently in the session will default to checked and will have a status of `Paired to this server`.

When the window opens it will send a broadcast message and all reachable clients on the same network. Every reachable client will appear in this window, including those connected to other servers. Clients connected to other servers will have status of `Paired to [Server IP]`.

Any client can be "stolen" from another server. It is best to do this when you are sure the client is not running on the other server.

### Rescanning For Clients
![image](https://user-images.githubusercontent.com/43618984/228603074-99aa3bc2-6121-41ed-a5a1-7985836c4fdf.png)

Pressing the button in the top right of the window will send out another broadcast and add any newly reachable clients to the list.