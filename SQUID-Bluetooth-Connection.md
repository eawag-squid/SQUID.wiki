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

![SQUID waiting for connection](https://github.com/eawag-squid/SQUID/blob/master/img/squid_with_ecboard_v3.jpg)

2. From your computer you must scan for new Bluetooth devices. See also here: [Connect a Bluetooth device in Windows](https://support.microsoft.com/en-sg/help/15290/windows-connect-bluetooth-device). The SQUID appears with its serial number.
3. When you select the new Bluetooth Device a Window appear asking for a Code: Confirm with **_Yes_**
4. Wait until new drivers are installed. This may take several minutes depending on your operating system. In Windows, the available SQUIDS should be visible in the Device Manager:

![BT Device Manager](https://github.com/eawag-squid/SQUID/blob/master/img/BT_devmgr_1.jpg)

There will two “Standard Serial over Bluetooth link (COMx)” be added . 

![BT COM Ports](https://github.com/eawag-squid/SQUID/blob/master/img/BT_comports.jpg)

5. Check with a terminal program which of the COM ports is the active one. Start your favorite terminal program and connect to the COM port and set Baudrate to 57600. Make sure under the settings "Terminal" to "Force On" both the Local Echo and Local Line Editing. The Local Line Editing ensures that the typed characters are only sent once you press "Enter". Otherwise, each character is sent immediately and setting the RTC is not possible, that is, it fails all the time. Hint: we discovered that on some keyboards, the "Enter Key" near the numerical pad does not work as "Enter". Only the "Enter Key" next the letters produces the desired effect.

![Example PuTTY](https://github.com/eawag-squid/SQUID/blob/master/img/putty_configuration.png)

As soon as the connection is established, the green LED on the modem is ON.

![SQUID waiting for connection](https://github.com/eawag-squid/SQUID/blob/master/img/squid_with_ecboard_v3_connected.jpg)

You will see the following output

```
***************  SQUID ***************
Serial Number: 17-022
Software Version: 5.3
Build date and time: Jan  9 2020 14:11:22

**************************************
Initializing LED/Buzzer...  DONE.
Checking battery...  DONE.
Initializing SD card...  DONE.
Initializing RTC...  DONE.
  Current time: 2020-01-13 07:49:44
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
  Cycle Time (s): 5
  Temp: aT: 0.075, bT: -0.075
  pH: pHref4: 4.00, pHref7: 7.00, pHref10: 10.00, pHcal4: 0.174, pHcal7: 0.015, pHcal10: -0.174, pHcalT: 20.41
  ORP: orpcalNeg220mV: -0.220, orpcal0: 0.000, orpcalPos220mV: 0.220, orpcalT: 25.00
  EC: ecCalRef: 0.0014130, ecCalRawValue: 550.00, ecCalT: 0.00, ecCalTalpha: 0.00
DONE.
Creating valid data file name... OK. File name: data0008.txt
Initializing the data file... OK. Software version written: 5.3
Initializing T... OK. 
Initializing pH... OK. 
Initializing ORP... OK. 
Initializing EC... OK.

------------------------- MENU -------------------------
1: Start Filemanager
2: Show version
3: Set date and time (RTC)
4: Reboot and start new data file
5: Sensor calibration menu
6: System configuration
9: Stop and power off
0: Quit
--------------------------------------------------------

==> Enter numeric option:
Time, Traw, pHraw, ORPraw, EC_Rraw, EC_Iraw, T, pH, ORP, EC
"Time": "2020-01-13 07:49:49" , "Traw": 290 , "T": 21.76 , "pHraw": 18781 , "pHmV": 0.023402 , "pH": 6.849886 , "ORPraw": 14147 , "orpmV": 0.163373 , "orp": 0.16 , "ECraw": [474529.0625000, 949179.8125000] , "ec": 0.0000016 , "VBat": "3.96
"Time": "2020-01-13 07:49:56" , "Traw": 290 , "T": 21.76 , "pHraw": 18757 , "pHmV": 0.023100 , "pH": 6.855578 , "ORPraw": 14143 , "orpmV": 0.163609 , "orp": 0.16 , "ECraw": [676197.1875000, 1371720.0000000] , "ec": 0.0000011 , "VBat": "3.94
"Time": "2020-01-13 07:50:01" , "Traw": 291 , "T": 21.84 , "pHraw": 18789 , "pHmV": 0.023503 , "pH": 6.848028 , "ORPraw": 14129 , "orpmV": 0.164432 , "orp": 0.16 , "ECraw": [676197.1875000, 1371720.0000000] , "ec": 0.0000011 , "VBat": "3.97
"Time": "2020-01-13 07:50:06" , "Traw": 291 , "T": 21.84 , "pHraw": 18836 , "pHmV": 0.024095 , "pH": 6.836886 , "ORPraw": 14142 , "orpmV": 0.163520 , "orp": 0.16 , "ECraw": [197061.5156250, 1437407.1250000] , "ec": 0.0000039 , "VBat": "3.95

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

### Programming the Bluetooth module

When you build your own SQUID (or assembly and operate the boards for the very first time) it is necessary to program the bluetooth module. The firmware will do that for you and set the according name (e.g. SQUID 17-022). It is required that you have programmed the serial number to the SQUID before (see [Set the Serial Number](https://github.com/eawag-squid/SQUID/wiki/Software#setting-the-serial-number)). Now put a jumper to the pin header as shown in the figure below and reset the SQUID by pressing the reset button. The LED close to the Bluetooth module starts blinking very fast. After a couple of seconds and as soon as the programming has finished the LED close to the Bluetooth module will blink slowly.

![SQUID waiting for connection](https://github.com/eawag-squid/SQUID/blob/master/img/reconfigure_bluetooth_module.jpg)
