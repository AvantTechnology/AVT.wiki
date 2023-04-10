# Setting Up the MCU
Currently there are two supported MCU types but the code will most likely work on any Arduino or Teensy board with minimal or no modification.

These currently supported boards are the:
* [Teensy 3.1/3.2](https://www.pjrc.com/teensy/teensy31.html)
* [Knockoff Arduino Nano](https://www.amazon.com/ATmega328P-Microcontroller-Compatible-Electronics-Development/dp/B086GNYXPH/)

Bang-for-buck the knockoff Arduino is clearly the winner at a quarter of a the price per unit. 

There is a trade-off though, as the Arduino only supports 5 volt logic and the Teensy only supports 3.3 volt logic.

## Programming the an MCU

1. Download and install the [Arduino IDE](https://www.arduino.cc/en/software) if it is not installed.
2. **(Only if using Teensy)** Download and install [Teensy support for the Arduino IDE](https://www.pjrc.com/teensy/td_download.html) 
3. Download and save the latest [AVT MCU code](https://github.com/AvantTechnology/AVTSuiteCore/tree/main/Arduino/avt2).
4. Open the `.ino` code file with the Arduino IDE.
5. Plug in the microcontroller board and select the correct board under Tools -> Board. Then select the correct port under Tools -> Port.

![image](https://user-images.githubusercontent.com/43618984/230925538-4d7b8599-0dd8-4627-94e4-2d2ee009fadf.png)


6. Comment or uncomment the `#define` statements at the top of the code so that only the microcontroller you're about to program is uncommented.

![image](https://user-images.githubusercontent.com/43618984/230926878-74876dfc-0401-4812-a1d2-c685ca9047fe.png)

7. Press the upload button!

![image](https://user-images.githubusercontent.com/43618984/230927304-e63f970a-e72b-420b-a5d6-0bbd75069f9f.png)


## Using the MCU
1. Connect the programmed MCU into the server computer. 
2. Open up the [[MCU Configuration Window]] and enter the MCU's COM port and use `9600` as the baud rate.
3. Click "Save" and wait for the MCU to connect (indicated by the MCU icon turning blue). See [Main Window: Open MQTT Configuration Window](https://github.com/AvantTechnology/AVTServer/wiki/Main-Window#l-open-mcu-configuration-window) for more information.




  