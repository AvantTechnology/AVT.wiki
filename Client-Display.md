![image](https://user-images.githubusercontent.com/43618984/230127400-08607f05-572a-4bfc-87e8-89887c98bb8d.png)

# Client Display
Represents a client and its properties.

Depending on the context, certain properties or interactions may be hidden.

## `A:` Heartbeat Icon
This icon helps visualize the connection status of the client to the server. 

Clients that are paired to the server will send out a heartbeat every 5 seconds visualized by the heart icon turning bright red and then fading out to grey.

If the icon is solid grey, then the server has not received a heartbeat from the client and the client can be considered disconnected.

|Icon |Description |
|--|--|
|![image](https://user-images.githubusercontent.com/43618984/230133977-3652852b-f2d6-42a9-9e89-bac365e59443.png)| Any shade of red means that the server has received a heartbeat from the client within the last 5 seconds.|
|![image](https://user-images.githubusercontent.com/43618984/230134347-e40869a5-3238-4b20-9f32-197a021919e7.png)| Any shade of lime means that the server has received a heartbeat from the client within the last 5 seconds, but the client is using an incorrectly configured IP (Loopback or APIPA IP). This will usually resolve itself after a short while.|
|![image](https://user-images.githubusercontent.com/43618984/230135506-9a4957ff-d373-4bc8-91bb-2fc170a4242f.png)| A solid grey heart icon means that the server has not received a heartbeat for at least 5 seconds.|





