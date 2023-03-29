![image](https://user-images.githubusercontent.com/43618984/228629916-32872d8f-c72a-4ea2-a3b6-39a041433ce7.png)

## Client Tools Window
This window is for convivence and can perform several basic actions on the selected client systems.

By default, clients that are currently in the session will default to checked and will have a status of `Paired to this server`.

When the window opens it will send a broadcast message and all reachable clients on the same network. Every reachable client will appear in this window, including those currently connected to other servers. Clients connected to other servers will have status of `Paired to [Server IP]`.

### Client System
Can send basic Wake On Lan, shutdown, and reboot commands to selected clients.

### SNMP
Can set the outlet status of a specific SNMP outlet IP or an IP defined by each selected client's Flow Property Variables. See [[Client Flow Properties / Property References]].
