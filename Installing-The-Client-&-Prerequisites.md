## Installation
Create a folder at the path `C:\AVTClient` and place the [latest client](https://github.com/AvantTechnology/AVTClient/releases) in that folder.

> [!WARNING] 
> Experimental client installer only for reliability server: [AVTClientInstaller.zip](https://github.com/user-attachments/files/19371179/AVTClientInstaller.zip)

## Prerequisites

### .NET 4.8
Both the server and the client applications run on the .NET framework version 4.8. 

Most of the time Windows already has support for this, so its worth just seeing if the application will run first.

If the application does not start, install the [.NET Framework 4.8 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48).

### Task Scheduler Entry
In order for the client to automatically start when the system does, a task scheduler entry needs to be created. 

1. Open up the Windows Task Scheduler by typing "Task Scheduler" in the start menu.

2. Click "Create Task"

![image](https://user-images.githubusercontent.com/43618984/230630423-94c97e9f-41fd-4a5d-b5a3-dcaae68122af.png)

3. In the General tab, name the task "AVTClient" and check the "Run with highest privileges" box.

![image](https://user-images.githubusercontent.com/43618984/230630708-e2987a56-f48f-458f-a734-03ea2a841060.png)


4. In the Triggers tab, click "New" at the bottom and change the "Begin the task" dropdown to "At log on" and click OK.

![image](https://user-images.githubusercontent.com/43618984/230630984-71931cc3-1bcb-4f43-9f70-2c6b26c8a15d.png)

5. In the Actions tab, click "New" at the bottom and change the "Program/script" to the AVTClient application in `C:\AVTClient` and click OK.

![image](https://user-images.githubusercontent.com/43618984/230631582-1bfc76f0-7faf-4231-863e-a33bf2580241.png)

6. Finally click "OK" to create the task.

![image](https://user-images.githubusercontent.com/43618984/230631727-4598f4e8-e631-47a8-9e20-4f64dd407ce0.png)


### SmartMonTools
SmartMonTools is required to get drive information. 

Install the [latest SmartMonTools here](https://sourceforge.net/projects/smartmontools/files/)


### CrystalDiskInfo
CrystalDiskInfo is required to get drive information. 

Install the [latest CrystalDiskInfo here](https://crystalmark.info/en/download/)

Make sure you download the installer and not the portable version:

![image](https://github.com/user-attachments/assets/bacd1657-697f-4dad-a898-1dc047365e06)

The executable should exist in `C:\Program Files\CrystalDiskInfo\DiskInfo64.exe`

We have seen issues on some systems where the CrystalDiskInfo settings will change seemingly randomly, resulting in drives no longer showing up in CDI.

Our best fix is to replace `C:\Program Files\CrystalDiskInfo\DiskInfo.ini` with the one in [DiskInfo.zip](https://github.com/AvantTechnology/AVT/files/14857998/DiskInfo.zip) and make the file READ ONLY.


### Workloads
Download this combined workloads zip file: [Workloads.zip](https://github.com/AvantTechnology/AVT/files/14780951/Workloads.zip)


And extract the contents into your `C:\` directory. 

Confirm that these paths exist:
* `C:\iometer\IOmeter.exe`
* `C:\JustIO\JustIO.exe`
* `C:\vdbench50407\vdbench.bat`
* `C:\diskspd\diskspd.exe`
 
If you plan on using BurnInTest nodes:
* Install BurnInTest 8.1 to the default location
* Copy blank.bitcfg from [blank.zip](https://github.com/user-attachments/files/15959345/blank.zip) to `C:\Program Files\BurnInTest\blank.bitcfg`


### Windows Device Console (devcon.exe)
The windows device console can be used to rescan or remove devices.

Download the utils zip file:
[utils.zip](https://github.com/AvantTechnology/AVT/files/11254109/utils.zip)

Extract the contents into your `C:\` directory.

Ensure the path `C:\utils\devcon.exe` exists.

### Micron Vendor Commands
In order to use the Micron Vendor Commands nodes, the MicronVendorCommands application must exist on the client computer.

Download the [latest version of the MicronVendorCommands application here](https://github.com/AvantTechnology/MicronVendorCommands/releases)

Copy it to the client system so that it exists at the path: `C:\NVMeVU\MicronVendorCommands.exe`

Also don't forget to copy the DLLs! 


### Wake On Lan
In order for Wake On Lan to work the computer must be configured to wake on magic packets.

Sometimes this involves changing settings in the BIOS. Usually this would be under a "power management" section.

Additionally, some settings in Windows need to be changed. [This tutorial](https://www.windowscentral.com/how-enable-and-use-wake-lan-wol-windows-10) does a pretty good job of explaining how to enable those settings.

Some systems can be trickier than others. Check wiki page [[WOL Hardware Setup]] if there is a guide for your system. If you have a tricky system and figure it out, please update that page with the system name and your notes!


### Boot To Desktop
Lastly, to allow the client to run after the system boots up, Window must boot to desktop. 

[This tutorial](https://www.howtogeek.com/754630/how-to-boot-straight-to-the-desktop-on-windows-10/) outlines how to set Windows up to do that.