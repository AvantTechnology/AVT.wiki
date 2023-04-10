# Overview
The test flow mechanism is the heart of this automatic testing suite. It provides near infinite flexibility when designing a flow and allows for quick tweaks and changes to flows without lengthy interruptions to testing.

Flows can be loaded, saved, and created in the [[Flow Designer Window]].

Each flow is made up of nodes (test actions) and connections between nodes.

A valid flow needs to have exactly one "entry node" which defines where the flow begins. The entry node is generally where a flow containing a loop will loop back to. See [[Flow Best Practices]] for more information.

Similar to the "entry node" a flow can optionally have exactly one "cleanup entry node" which can define a separate section to automatically run after the flow ends for any reason.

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


## Ports
A node can have any number of "ports" which get triggered depending on the results of the node's action. These are displayed at the bottom of the node as little tabs. 

![image](https://user-images.githubusercontent.com/43618984/230954659-9416ce1f-bb48-4e5d-8c62-b497ca5e4fb7.png)

The most common port will be the "Errors" port. This port is included with almost every node, and it will get fired if there is any problem performing the test action. 

Ports are used to create connections to other nodes in order to build out a test flow. 

![image](https://user-images.githubusercontent.com/43618984/230954193-7efe1b69-cc1f-4a35-93aa-a6db0ee71058.png)
