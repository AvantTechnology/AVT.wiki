![image](https://user-images.githubusercontent.com/43618984/228350348-da8d471d-147d-4c5b-8c85-99b697b350cc.png)

## `A:` Start/Stop All Clients
The play and pause buttons will respectively start and stop the current session on all clients.

## `B:` Current Session Name
Current session name as configured in the [[Server Configuration Window]]. 

This name will also be used as the folder name for which all the session data is contained.

## `C:` Current Flow File Path
Current flow file path as set by the [[Flow Designer Window]]. 

The flow will be continuously validated as the clients and their configurations change. 

|Text Color |Description |
|-|-|
|![image](https://user-images.githubusercontent.com/43618984/228355669-8741a135-e2fb-4077-9108-651e4301a0b3.png)|Green text indicates that validation has passed and the flow can be run.|
|![image](https://user-images.githubusercontent.com/43618984/228355778-d0bea401-0ca9-4b29-b8de-7c20a1eb03b6.png)|Red text indicates a validation failure. Hovering the mouse over the red text will reveal more information about which clients have failed validation.|


## `D:` Dead Mans Switch Status
Shows the status of the "Dead Mans Switch" if configured in [[Server Configuration Window]] for power outage detection.

Hovering the mouse over the icon will reveal more information about the status.

|Icon |Description |
|-|-|
|![image](https://user-images.githubusercontent.com/43618984/228357189-70ddbe60-71d0-442d-b8d7-f6b20273c065.png)|Dead Mans Switch is disabled.|
|![image](https://user-images.githubusercontent.com/43618984/228358629-743701a0-a312-485f-bbbf-837e2ddcf0d2.png)|Pinging the Dead Mans Switch has recently been successful.| 
|![image](https://user-images.githubusercontent.com/43618984/228359100-98f3009d-37f1-44af-9588-88ebb3caad8f.png)|Pinging the Dead Mans Switch has recently been unsuccessful.|
|![image](https://user-images.githubusercontent.com/43618984/228359306-71ee247b-ae53-4abd-8f7b-f7a3e38cda56.png)|Pinging the Dead Mans Switch has been unsuccessful for the amount of time configured in the [[Server Configuration Window]] and the Dead Mans Switch Flow has been run. **OR** The Dead Mans Switch Flow has failed validation.


## `E:` Open [[Server Configuration Window]]

## `F:` Open [[Comments Window]]

## `G:` Open [[Flow Designer Window]]

## `H:` Open [[Add Clients Window]]

## `I:` Open [[Client File Operations Window]]

## `J:` Open [[Client Tools Window]]

## `K:` Open [[Thermal Chamber Configuration Window]]
Opens the [[Thermal Chamber Configuration Window]] and will show the connection status of the thermal chamber if enabled.

|Icon |Description|
|--|--|
|![image](https://user-images.githubusercontent.com/43618984/228375308-95b3449d-ad89-4fbb-91f2-2d97dce0aa64.png)|Thermal chamber disabled or disconnected.|
|![image](https://user-images.githubusercontent.com/43618984/228375740-60c813b1-cf1a-465c-a806-95e0bf563ac4.png)|Thermal chamber connected.|


## `L:` Open [[MCU Configuration Window]]
Opens the [[MCU Configuration Window]] and will show the connection status of the MCU if enabled.

|Icon |Description|
|--|--|
|![image](https://user-images.githubusercontent.com/43618984/228375375-e0aeedf5-d4cf-4c30-8345-244f010c1af7.png)|MCU disabled or disconnected.|
|![image](https://user-images.githubusercontent.com/43618984/228375767-c6a4b762-7544-4c07-a9bc-e90e1142f09e.png)|MCU connected.|


## `M:` Open [[MQTT Configuration Window]]
Opens the [[MQTT Configuration Window]] and will show the connection status of the MQTT broker if enabled.

|Icon |Description|
|--|--|
|![image](https://user-images.githubusercontent.com/43618984/228375413-b686183e-b381-4c6c-bb05-a337ab8d6652.png)|MQTT disabled or MQTT broker disconnected.|
|![image](https://user-images.githubusercontent.com/43618984/228375827-cac89c74-e912-46d1-85dd-3fcaa531ef68.png)|MQTT broker connected.|


## `N:` Open [[Log Viewer Window]]
Opens the [[Log Viewer Window]] and will show the status of the worst error in the log.

Opening the log viewer will clear the warning icon status.

|Icon |Description|
|--|--|
|![image](https://user-images.githubusercontent.com/43618984/228373775-a220855f-dc48-46b2-8b6f-043c2746d29e.png)|No warnings or errors in the log.|
|![image](https://user-images.githubusercontent.com/43618984/228374247-cb15e3e6-cb40-43d5-bcdb-4f3528fc21eb.png)|Warnings in the log.|
|![image](https://user-images.githubusercontent.com/43618984/228374032-698edfc7-fc17-4f6a-80aa-a4e13f4bb10a.png)|Errors in the log.|


## `O:` Session Clients
This area shows the clients currently associated with the session.

To add or remove clients, use the [[Add Clients Window]].

Each client is represented by a [[Client Display]] object. 
