## Installation
Create a folder at the path `C:\AVTServer` and place the [latest server](https://github.com/AvantTechnology/AVTServer/releases) in that folder.

## Prerequisites

### .NET 4.8
Both the server and the client applications run on the .NET framework version 4.8. 

Most of the time Windows already has support for this, so its worth just seeing if the application will run first.

If the application does not start, install the [.NET Framework 4.8 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48).


### ASRock Management Tool
To control an ASRock BMC, the management tool needs to be installed on the server computer.

1. Download and launch the [ASRock Rack Server Management Utility](https://www.asrockrack.com/support/SMU.asp)
2. When prompted to select the destination location, enter `C:\asrrmgmttool`

![image](https://user-images.githubusercontent.com/43618984/231830121-219fc48e-2d45-4dbd-b60a-55f771d88b62.png)

3. Complete the install
 
### RACADM
To control a RACADM iDRAC device, the racadm tool needs to be installed on the server computer.

1. Download and extract the contents of [rac5.zip](https://github.com/AvantTechnology/AVT/files/11224982/rac5.zip) file to the `C:\` directory.
2. Ensure that the path `C:\rac5\racadm.exe` exists.