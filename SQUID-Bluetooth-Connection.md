With the latest hardware and software version, the SQUID can be reached wirelessly via a Bluetooth modem.
The Bluetooth modem on the SQUID works in the Serial Port Profile (SPP) and is supported by the common OS drivers. The baud rate on the virtual COM port is **57600 Baud**.
With a usual terminal program ([PuTTY](https://putty.org/), [Tera Term](https://ttssh2.osdn.jp/index.html.en), [Hterm](http://www.der-hammer.info/terminal/), etc) , the current debug output stream can be viewed. It also allows to set the SQUID in a ZModem mode and thereby write bidirectional files directly from and to the SD card.
Another feature is a simple user menu that allows the RTC to be set or a reboot to be triggered.

## Prerequisites
* If your computer does not have a built in Bluetooth radio, install one e.g. [Bluetooth USB dongle](https://en.wikipedia.org/wiki/Bluetooth).
* Install a terminal program e.g. [PuTTY](https://putty.org/), [Tera Term](https://ttssh2.osdn.jp/index.html.en), [Hterm](http://www.der-hammer.info/terminal/), etc
* To download files from the SQUID an additional software is required. Download and install the [SQUID zGUI Tool](https://github.com/eawag-squid/SQUID/wiki/Software#squid_zgui-windows-utility).

## Establishing Bluetooth Connection
The SQUID, like other devices (e.g. mobile phone), is paired with the PC. 
1. Switch on the SQUID. A red blinking LED is normal and indicates that the modem is waiting for a connection

![SQUID waiting for connection](https://github.com/eawag-squid/SQUID/blob/master/img/BT_blinking_red.jpg)

2. From your computer you must scan for new Bluetooth devices. See also here: [Connect a Bluetooth device in Windows](https://support.microsoft.com/en-sg/help/15290/windows-connect-bluetooth-device). The SQUID appears with its serial number.
3. When you select the new Bluetooth Device a Window appear asking for a Code: Confirm with **_Yes_**
4. Wait until new drivers are installed. This may take several minutes depending on your operating system. In Windows, the available SQUIDS should be visible in the Device Manager:

![BT Device Manager](https://github.com/eawag-squid/SQUID/blob/master/img/BT_devmgr_1.jpg)

There will two “Standard Serial over Bluetooth link (COMx)” be added . 

![BT COM Ports](https://github.com/eawag-squid/SQUID/blob/master/img/BT_comports.jpg)

5. Check with a terminal program which of the COM ports is the active one. Start your favorite terminal program and connect to the COM port and set Baudrate to 57600.

![Example PuTTY](https://github.com/eawag-squid/SQUID/blob/master/img/putty_configuration.png)

As soon as the connection is established, the green LED on the modem is ON.

![SQUID waiting for connection](https://github.com/eawag-squid/SQUID/blob/master/img/BT_blinking_green.jpg)

You will see the following output

```
***************  SQUID ***************
Serial Number: 17-022
Software Version: 5.2
Build date and time: Sep  2 2019 15:59:19

**************************************
Initializing LED/Buzzer...  DONE.
Checking battery...  DONE.
Initializing SD card...  DONE.
Initializing RTC...  DONE.
  Current time: 2019-09-14 13:54:54
Reading RTC configuration... 
  Reading... RTC.CFG OK.
  Parsing RTC config file... 
  Year... 19
  Month ... 1
  Day ... 30
  Hour ... 14
  Minute ... 30
  Second ... 0
  Go-Flag... 0
  No change to RTC
 DONE.
Setting SQUID default config... DONE.
Reading the SQUID config file...   SENS_V5.CFG found. 
Settings & Calibrations:
  pH enabled: 1  pH delay (ms): 0
  EC enabled: 1
  ORP enabled: 1
  ORP delay (ms): 0
  Cycle Time (s): 2
  Temp: aT: 0.075, bT: -0.075
  pH: pHref4: 4.00, pHref7: 7.00, pHref10: 10.00, pHcal4: 0.174, pHcal7: 0.000, pHcal10: -0.174, pHcalT: 25.00
  ORP: orpcalNeg220mV: -0.220, orpcal0: 0.000, orpcalPos220mV: 0.220, orpcalT: 25.00
  EC: ecCalRef: 0.0014130, ecCalRawValue: 550.00, ecCalT: 25.00, ecCalTalpha: 2.00
DONE.
Creating valid data file name... OK. File name: data0051.txt
Initializing the data file... OK. Software version written: 5.2
Initializing T... OK. 
Initializing pH... OK. 
Initializing ORP... OK. 
Initializing EC... OK.

------------------------- MENU -------------------------
1: Start Filemanager
2: Show Version
3: Set date and time (RTC)
4: Reboot and start new data file
5: Sensor calibration menu
6: System configuration
0: Quit
--------------------------------------------------------

==> Enter numeric option:
Time, Traw, pHraw, ORPraw, EC_Rraw, EC_Iraw, T, pH, ORP, EC
"Time": "2019-09-14 13:54:59" , "Traw": 327 , "T": 24.55 , "pHraw": 20207 , "pHmV": 0.041641 , "pH": 6.280954 , "ORPraw": 13768 , "orpmV": 0.188603 , "orp": 0.19 , "ECraw": [65953.0312500, 849413.2500000] , "ec": 0.0000119 , "VBat": "4.06
"Time": "2019-09-14 13:55:03" , "Traw": 328 , "T": 24.62 , "pHraw": 20251 , "pHmV": 0.042196 , "pH": 6.271572 , "ORPraw": 13765 , "orpmV": 0.188779 , "orp": 0.19 , "ECraw": [-632786.4375000, 316352.7812500] , "ec": -0.0000012 , "VBat": "4.07
```
During the measurement loop, a small menu can be called up at any time. For this must be sent at least five * (*****).

```
------------------------- MENU -------------------------
1: Start Filemanager
2: Show Version
3: Set date and time (RTC)
4: Reboot and start new data file
5: Sensor calibration menu
0: Quit
--------------------------------------------------------

==> Enter numeric option:
```
Menu item 1 changes to ZModem mode. The HELP command enables this menu to be displayed at any time. The DIR and DEL commands can also be executed with the terminal program. With EXIT you leave the menu. Sending and receiving files are only possible with software that supports the ZModem protocol.
Menu item 2 shows the current firmware version and the serial number. Menu item 3 can be used to reset the real-time clock in the SQUID.

With 0 you return to the measurement loop.

If you want to make sure that a new file is created after leaving the menu, then you have to solve this via menu item 4 (Reboot).

6. To download files from the MicroSD card, an additional software is required.

### Know Issues with Bluetooth

We observed issues with standard Windows10 Bluetooth driver software. 
When an USB to Bluetooth dongle is disconnected and connected to a different USB port on your computer, all virtual COM ports are reassigned. This leads to problems that the according COM port is blocked by a hidden “Standard Serial over Bluetooth link (COMx)”!
If that happens, check for hidden devices in Windows Device Manager and uninstall the doubled Generic Bluetooth Radio.



