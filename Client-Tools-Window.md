![image](https://user-images.githubusercontent.com/43618984/231838359-af39bcf8-5926-47f2-801f-1a56fe850c29.png)

## Client Tools Window
This window is for convivence and can perform several basic actions on the selected client systems.

Each client is represented by a [[Client Display]] object.

By default, clients that are currently in the session will default to checked and will have a status of `Paired to this server`.

When the window opens it will send a broadcast message and all reachable clients on the same network. Every reachable client will appear in this window, including those currently connected to other servers. Clients connected to other servers will have status of `Paired to [Server IP]`.

Each section can be collapsed by clicking the its dark grey header.

### Client System
Can send basic Wake On Lan, shutdown, and reboot commands to selected clients.

### SNMP
Can set the outlet status of a specific SNMP outlet IP or an IP defined by each selected client's Flow Property Variables. See [[Client Flow Properties / Property References]].

Link a property reference by clicking the link icon: 

![image](https://user-images.githubusercontent.com/43618984/228633264-12936157-3fbd-442a-a3d1-821bd401f007.png)


### RACADM
Can send RACADM power up, shutdown, and force shutdown commands to a specific IDRAC IP or an IP defined by each selected client's Flow Property Variables. See [[Client Flow Properties / Property References]].

Link a property reference by clicking the link icon: 

![image](https://user-images.githubusercontent.com/43618984/228633264-12936157-3fbd-442a-a3d1-821bd401f007.png)

### ASRock BMC
Can send ASRock BMC power on, power off, shutdown, power cycle, and power reset commands to a specific BMC IP or an IP defined by each selected client's Flow Property Variables. See [[Client Flow Properties / Property References]].

Link a property reference by clicking the link icon: 

![image](https://user-images.githubusercontent.com/43618984/228633264-12936157-3fbd-442a-a3d1-821bd401f007.png)
