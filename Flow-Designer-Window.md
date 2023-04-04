![image](https://user-images.githubusercontent.com/43618984/229573439-2a643c77-c6e7-40a3-afa7-260851931dcf.png)

# Flow Designer Window
This window allows a user to load, save, and design a test flow for the session. 

Each flow needs to have an entry node which can be set by clicking the flag icon on the node. The entry node is where every flow begins and generally where the flow loops if designed in such a way. See [Creating a Flow Basics](https://github.com/AvantTechnology/AVTServer/wiki/Creating-a-Flow-Basics) for more information. 

## `A:` Open Flow
Opens a flow JSON file and also selects it as the flow for the session.

## `B:` Save Flow
Saves the current flow if there is a flow file currently open. 

If there is no flow file currently open the user will be prompted to pick a location and name for the flow file, similar to a "Save As".

The saved flow file will bet set as the flow for the session.

## `C:` Save Flow As
Prompts the user to pick a location and name for the flow file.

The saved flow file will bet set as the flow for the session.

## `D:` New Flow
Clears the flow canvas and closes any open flow file.

## `E:` Auto Arrange Nodes
Attempts to auto-arrange nodes so that nodes do not overlap but are tightly packed. 

**NOTE:** This feature is experimental and may not always improve the layout of the flow.

## `F:` Center View
Will scale and center the flow so that all nodes are in view.

## `G:` Validate Flow
Performs a validation on the entire flow ensuring that node properties are reasonable and that nodes are connected properly. 

Pass or fail results will appear in a messages section at the bottom of the flow designer window.

![image](https://user-images.githubusercontent.com/43618984/229833014-043d5263-c236-4947-b4ac-15cc8040a9ec.png)

![image](https://user-images.githubusercontent.com/43618984/229833763-b0b6db38-1cb8-4589-a028-497be3d20b95.png)

Underlined messages can be clicked and will focus the view on the referenced node.

Clicking the "Clear" button will clear and hide the messages section.

## `H:` Help

## `I:` Search Node

## `J:` Current Flow Path

## `K:` Node Toolbox

## `L:` Flow Canvas