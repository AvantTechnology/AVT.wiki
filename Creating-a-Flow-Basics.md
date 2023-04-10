# Creating a Flow Basics
The test flow mechanism is the heart of this automatic testing suite. It provides near infinite flexibility when designing a flow and allows for quick tweaks and changes to flows without lengthy interruptions to testing.

Each flow is made up of nodes and connections between nodes.

## Nodes
A node represents a test action such as shutting down the client system or incrementing a cycle counter.

![image](https://user-images.githubusercontent.com/43618984/230947216-2d035371-b41b-454a-b4f1-0e2aacd77774.png)

### Ports
A node can have any number of "ports" which get triggered depending on the results of the node's action. These are displayed at the bottom of the node as little tabs. 

![image](https://user-images.githubusercontent.com/43618984/230947695-e01a70d9-de2e-4e5c-87bc-1f29f924f190.png)

The most common port will be the "Errors" port. This port is included with almost every node, and it will get fired if there is any problem performing the test action. 