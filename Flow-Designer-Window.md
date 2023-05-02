![image](https://user-images.githubusercontent.com/43618984/229573439-2a643c77-c6e7-40a3-afa7-260851931dcf.png)

# Flow Designer Window
This window allows a user to load, save, and design a test flow for the session. 

Each flow needs to have an entry node which can be set by clicking the flag icon on the node. The entry node is where every flow begins and generally where the flow loops if designed in such a way. 

**See [[Creating a Flow Basics]] for more information.**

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
Opens a help text dialog.

![image](https://user-images.githubusercontent.com/43618984/235787550-c861cabd-d7e1-4b01-8a5c-127eae597a74.png)


## `I:` Search Node
Opens a search dialog where the user can search for all or part of a node's key.

![image](https://user-images.githubusercontent.com/43618984/230116304-5c6f17a4-e0d9-46c4-8d05-b9ffc5b0e03d.png)

## `J:` Current Flow Path
Displays the path of the currently open flow file. 

This file will also be selected as the flow for the session when the flow designer is closed.


## `K:` Node Toolbox
This section lists all nodes grouped by category.

Clicking a category title will collapse the group and hide all nodes inside.

Clicking a node will add it to the flow canvas at the top left.

## `L:` Flow Canvas
This is where nodes can be configured, arranged, and connected.

Left clicking and dragging on a node will mode it.

Left clicking and dragging on the canvas will move the view. 

Hold CTRL and click multiple nodes to select them and move them as a group.

While nodes are selected, CTRL+D will duplicate any selected nodes. 

Scrolling with the scroll wheel or clicking the zoom control buttons in the top right, will zoom in and out of the flow.

Double clicking a node's port will begin creating a connection which can be completed by clicking another node. 

Right clicking while creating a connection will cancel the connection.


### For more detailed information about nodes and creating flows, see [[Creating a Flow Basics]].