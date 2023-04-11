# Client Flow Properties & Property References
Because the flow is shared among all clients in the session, node properties will be the same for all clients. There may be cases where you would want to use different node property values per client, such as MCU pin number, or SNMP outlet number. This can be done using "property references".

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