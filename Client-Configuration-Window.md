![image](https://user-images.githubusercontent.com/43618984/230444968-8f7b4daf-3c0a-48ad-9822-87d66bf3c095.png)

# Client Configuration Window
This window allows the user to change client variables and configure the client's test drives.

The client configuration window can only be opened when a flow is not running.

## Client Info Section
This section shows basic client properties and allows the user to change the cycle and step counters for the client.

See [[Using Cycles & Steps]] for more information about the built-in counters. 

## Flow Properties
This section allows the user to add and set flow property reference values for the client.

Flow property references allow each client to use unique values for the globally shared flow. Some examples of this can be: MCU pin number, IDRAC IP, or MQTT outlet name.

Clicking the `Add Property` button will open the [[Property References Dialog]] and the user can pick a property reference from the current flow, or create a new one. 

Clicking the red trashcan icon next to an existing flow property will delete it. 

See [Client Flow Properties & Property References](https://github.com/AvantTechnology/AVT/wiki/Client-Flow-Properties--&-Property-References) for more information. 

## Test Drives
This section allows the user to select which drives on the client to include in the test. 

Drives can be selected by clicking the checkmark to their right. Drives highlighted in blue are selected.

When the client configuration window opens the client will try to rescan drives. 

| Icon | Description |
|--|--|
|![image](https://user-images.githubusercontent.com/43618984/230469463-9b61a32a-2b85-4152-a8ee-18db8e6791fb.png)| Select all drives|
|![image](https://user-images.githubusercontent.com/43618984/230469249-8ce4a99a-c98c-4085-a40a-0c97d867443c.png)| De-select all drives|
|![image](https://user-images.githubusercontent.com/43618984/230468571-601a66d3-4227-4b9d-92ae-c7fdd207e08b.png)| Request a rescan from the client|

The user will be warned if the C:\ drive is selected for the test or all test drives do not have the same firmware version.





