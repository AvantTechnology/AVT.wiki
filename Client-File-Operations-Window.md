![image](https://user-images.githubusercontent.com/43618984/228605699-7dcddaac-1335-4f6e-bfdd-7af5bb4df6bf.png)

## Client File Operations Window
This window can be used to transfer, copy, move, and delete files and directories on clients. Additionally it is used to update the client software.

Each client is represented by a [[Client Display]] object.


### File Transfer
This mode can transfer a file from the server system to the client systems with a size limit of 50MB.

### Update Client
![image](https://user-images.githubusercontent.com/43618984/228613310-62625b56-17bf-499c-8983-3d295b5a98ca.png)

This mode will update the client software and optionally restart the client.

See [[Mass Updating Client Software Remotely]] for more detailed instructions on how to use the update client feature.

The update is complete when the client is restarted. However if you want to update many clients without interrupting running sessions you can disable restarting of the client. This means that the next time the client restarts as a component of its flow, it will be the running the updated version.