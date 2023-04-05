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

## `B:` Client Name
Displays the system name of the client.

## `C:` Client Status
This is where general status messages appear for the client.

When running a flow, the title of the currently running nodes will appear here.

## `D:` Drives Temperature Range
This section shows the minimum and maximum temperatures of all the client's test drives. 

## `E:` Drives Total Warnings
This section shows the total and unsuppressed error counts for all the client's test drives.

Clicking this section will suppress errors.

If there are unsuppressed errors, the total warnings section will appear red and show the unsuppressed error count in parenthesis.

![image](https://user-images.githubusercontent.com/43618984/230137991-4411cde1-2ddf-4e31-9339-d90a41af2623.png)

Detailed error information can be viewed for each drive in the [[Drive Detail Window]].

## `F:` Current Flow State
This section displays the current cycle and step information for the client's flow.

In order for this to be accurate, the flow must actually use the built-in cycle and step counters. See [[Using Cycles & Steps]].

## `G:` Client Version
This section reflects the client's application and core versions. 

This is normally hidden for clients when displayed in the main window.

## `H:` Client Interaction Section
This section contains general user interactable buttons or toggles depending on the context.

|Icon |Description |
|--|--|
|![image](https://user-images.githubusercontent.com/43618984/230141978-9c0475f2-888e-45cd-b1ec-8a21c2403695.png)|This toggle allows the client to be selected from a list of other clients. A blue checkmark indicates that the client is selected.|
|![image](https://user-images.githubusercontent.com/43618984/230143189-9f57bd87-6c41-4b9e-bf4d-f8ff4cee6a65.png)|This button opens the [[Client Configuration Window]].|
|![image](https://user-images.githubusercontent.com/43618984/230143718-b42e691e-71ac-4cde-8a2b-abd63a6e3b16.png)|This button will start or stop the flow for the client.|


## `I:` Test Drives
This section lists the client's test drives and can be collapsed or expanded by clicking on the anywhere on the dark grey section of the client display.

The client's test drives can be configured in the [[Client Configuration Window]].

Each drive will display its physical disk number, model name, serial number, and temperature/status.

A drive will appear red if it has unsuppressed errors.

![image](https://user-images.githubusercontent.com/43618984/230145968-04e29e03-6456-4161-b3d7-3e046d9f393f.png)

Double clicking a drive will open its [[Drive Detail Window]] which will show detailed SMART and error information for the drive.




