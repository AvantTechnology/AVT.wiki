# Overview
The test flow mechanism is the heart of this automatic testing suite. It provides near infinite flexibility when designing a flow and allows for quick tweaks and changes to flows without lengthy interruptions to testing.

Flows can be loaded, saved, and created in the [[Flow Designer Window]].

Each flow is made up of nodes (test actions) and connections between nodes.

### Entry Node
A valid flow needs to have exactly one "entry node" which defines where the flow begins. The entry node is generally where a flow containing a loop will loop back to. See [[Flow Best Practices]] for more information.

### Cleanup Entry Node
Similar to the "entry node" a flow can optionally have exactly one "cleanup entry node" which defines a separate section to run after the flow ends for any reason. This separate section can be used to "cleanup" the flow by stopping any running workloads, setting the oven back to a safe temperature, or anything else that the nodes will allow.

### Flow Ending Conditions
Once a flow is started there are only two scenarios which will cause it to end:

* **A disconnected port is triggered:** This can be intentional if you design the flow to stop after a specific condition by leaving the node's ports disconnected. Or it can be accidental, when a the flow goes along an unanticipated path and triggers a disconnected port (most of the time this is the "Errors" port).
* **The flow is manually halted:** If the user clicks the stop button the flow will be immediately terminated.

After either scenario, if a "cleanup entry node" exists, it will be run.

### Flow Validation
A flow needs to be validated before it can be run. Validation ensures that nodes are connected correctly and node properties are within sane tolerances.

Validation happens automatically when a flow is set, but it can be manually done in the flow designer using the [Validate Button](https://github.com/AvantTechnology/AVTServer/wiki/Flow-Designer-Window#g-validate-flow). 

# Nodes
A node represents a test action such as shutting down the client system or incrementing a cycle counter.

![image](https://user-images.githubusercontent.com/43618984/230947216-2d035371-b41b-454a-b4f1-0e2aacd77774.png)

## Node Title
A newly created node will have a title assigned to it based on the node type. This title is fully editable, and can be changed to anything.

Each time a node runs, its title is displayed in the client's status message. It can be helpful to change the node titles to something more descriptive of the node's role in the greater test flow.

![image](https://user-images.githubusercontent.com/43618984/230955610-f49e8a7d-f512-4baf-99c0-a7aea48e388a.png)

## Node Type
Every node will display its original type underneath the title. 

![image](https://user-images.githubusercontent.com/43618984/230956172-e0f558b1-1fe0-4129-bff7-15b6200cc84b.png)

## Node Key
Every node gets a unique key that identifies it in the flow. This key is referenced in the log files when the node is run or if there are any issues with the node.

Double clicking a node will copy its key to the clipboard. 

A node key can be searched with the [Flow Designer Window's Search Button](https://github.com/AvantTechnology/AVTServer/wiki/Flow-Designer-Window#i-search-node).

![image](https://user-images.githubusercontent.com/43618984/230956854-cddafe21-d8f2-4dd7-a79e-acfad661dde5.png)

## Node Buttons
### Set Entry Node Button
![image](https://user-images.githubusercontent.com/43618984/230973293-d8f428ee-4634-4867-bc1d-28875aa76769.png)

This button will set the node as the "entry node" for the flow. Any other nodes that were marked as the entry node will be reset. The entry node is displayed in green.

![image](https://user-images.githubusercontent.com/43618984/230973567-377ae17a-322d-4d0e-999f-74e0969828e0.png)

The entry node is where the flow begins and one is required for a valid flow.

### Set Cleanup Entry Node Button
![image](https://user-images.githubusercontent.com/43618984/230974226-ff40adac-d366-42e5-9fff-ae2d8965cf2f.png)

This button will set the node as the "cleanup entry node" for the flow. Any other nodes that were marked as the cleanup entry node will be reset. The cleanup entry node is displayed in brown.

![image](https://user-images.githubusercontent.com/43618984/230974710-11f1d9c0-f1f0-4363-b93a-7d81b302519b.png)

The cleanup entry node gets run after the flow ends for any reason. This can be used to ensure the client is in a known state such as stopping any workloads or setting an oven to a safe temperature.

The cleanup entry node is optional.

### Delete Node Button
![image](https://user-images.githubusercontent.com/43618984/230976132-92ea632f-327c-4a69-b9c3-ffbbf1f84b57.png)

This button deletes the node and any connections to or from it. 

## Node Note
Many nodes will have a note section just above the node properties that can describe the node's behavior and give insight into node properties.

![image](https://user-images.githubusercontent.com/43618984/230987115-916c546b-c7b5-46e9-a8b2-7aca7254d573.png)

If you feel that a certain node requires a note or an improved note, please list its node type in [**this issue**](https://github.com/AvantTechnology/AVTServer/issues/6).

## Node Properties
Nodes can have any number of properties. Each property has a name and type.

There are currently 5 types of properties:
| Type | Description | Example |
|--|--|--|
|`String`| Can be any sequence of numbers or characters| ![image](https://user-images.githubusercontent.com/43618984/231218046-8f880bb3-9854-46e7-b37d-2de4195a057b.png)|
|`Integer`| Can be any whole number|![image](https://user-images.githubusercontent.com/43618984/231217049-bfe2ff60-1983-4ced-8e53-4fb9eb2d3a83.png)|
|`Double`| Can be any number including fractional numbers| ![image](https://user-images.githubusercontent.com/43618984/231218412-6f4079a4-e951-4320-865d-0b8bdaf7d52d.png)|
|`Boolean`| Can be `Enabled` or `Disabled`| ![image](https://user-images.githubusercontent.com/43618984/231217557-3009ea5a-5e62-4538-9033-f3cad986ab81.png)|
|`Item Switch`| Similar to `String` but limited to a specific set of values| ![image](https://user-images.githubusercontent.com/43618984/231219126-c3a2b38e-f04d-4e44-ba7a-344373dd1df6.png)|

Because the flow is shared among all clients in the session, flow properties will be the same for all clients. There may be cases where you would want to use different flow property values per client, such as MCU pin number, or SNMP outlet number. This can be done using "property references".

### Property References
Property references allow each client to have a unique value for node properties.

When designing a flow, link a property reference by clicking the "link" icon:

![image](https://user-images.githubusercontent.com/43618984/231226100-c7b6ce58-32c7-4050-9b5b-1a8ba33f8781.png)

Clicking the link icon will open the [[Property References Dialog]]. The property references dialog will all you to pick or create a property reference that matches the original property's type.

After linking a property reference, its key will appear next to the property name preceded by an @ symbol:

![image](https://user-images.githubusercontent.com/43618984/231227224-b8333c72-b725-4547-9948-3c60257d1ecb.png)

Clear an existing property reference by clicking the red icon to the right of it:

![image](https://user-images.githubusercontent.com/43618984/231227663-2b2f8917-9693-42a7-bf53-b1e8980b9445.png)

When a property reference is used in a flow, each client in the session must define a value for it. 

Property reference values can bet set for each client in the [Client Configuration Window - Flow Properties section](https://github.com/AvantTechnology/AVTServer/wiki/Client-Configuration-Window#flow-properties).

## Node Ports
A node can have any number of "ports" which get triggered depending on the results of the node's action. These are displayed at the bottom of the node as little tabs. 

![image](https://user-images.githubusercontent.com/43618984/230954659-9416ce1f-bb48-4e5d-8c62-b497ca5e4fb7.png)

Ports are used to create connections to other nodes in order to build out a test flow. 

The most common port will be the "Errors" port. This port is included with almost every node, and it will get triggers if there is any problem performing the test action. 

Double click a port to begin creating a connection. Right click when creating a connection to cancel it.

Double clicking on a port with an existing connection will reset that connection and allow you to create a new one.

Complete a connection by clicking on another node.

![image](https://user-images.githubusercontent.com/43618984/230954193-7efe1b69-cc1f-4a35-93aa-a6db0ee71058.png)
