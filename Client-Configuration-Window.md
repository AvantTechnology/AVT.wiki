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

See [[Client Flow Properties / Property References]] for more information. 