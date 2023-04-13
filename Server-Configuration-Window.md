![image](https://user-images.githubusercontent.com/43618984/228580152-a411a1d6-6858-45c8-a3c6-52ecfdd95654.png)

## General
This section contains general setting for the current session.

### Session Logs Folder
This path is the root directory where all of the data for the sessions will be stored. Individual sessions will have create a folder in the directory with the [Session Name](#Session-Name).

### Session Name
Name for the session and will also be the folder name in the [Session Logs Folder](#Session-Logs-Folder) that contains the session's data. 

## Dead Man's Switch
This optional feature can be used to detect power outages and run a specific flow in an outage event in order to preserve test hardware. 

This feature works by intermittently sending a network ping to a device not connected to a battery backup. In the event of a power outage, the ping will fail, and after a set timeout a Dead Man's Switch flow will be run to perform safe shutdown or other recovery actions before battery backups deplete. 

A cheap router makes a great Dead Man's Switch ping device.

### Dead Man's Switch IP
The IP address of the device used for power outage detection.

### Timeout Minutes
How long the the Dead Man's Switch device needs to be un-pingable before a power outage is considered active and the Dead Man's Switch flow is run. 

### Timeout Flow
The flow file to run in the event of a power outage. This flow can be created like any other flow in the [[Flow Designer Window]].

It is recommended that this flow be very concise and not contain any loops. See [[Flow Best Practices]] for general guidelines on creating Dead Man's Switch flows. 

## Email Recipients
The selected CSV file will be used to replace the `[DEFAULT_RECIPIENTS]` wildcard when used with email nodes.

In order for emails to work correctly, the server's IP needs to be whitelisted. See [Installing The Server & Prerequisites](https://github.com/AvantTechnology/AVT/wiki/Installing-The-Server-&-Prerequisites).