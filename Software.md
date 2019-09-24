SQUIDs leaving Eawag are set up such that upon start, the booting software looks for a file with the name "FIRMWARE.BIN" on the SD card. This provides us an easy way to update and/or change the software for you, even if you don't have a programming device.

If a FIRMWARE.BIN file is found on the SD card it reads it and saves it to its program memory. If the FIRMWARE.BIN file is removed or not present on startup the squid will still start and execute the last successfully loaded FIRMWARE.BIN contained in the internal memory.
Further, two additional config files are needed to facilitate the sensor calibration and a basic way to set the RTC Time of the squid (SENS.CFG and RTC.CFG). A more detailed description for the usage of the individual files is included below.

With the latest contribution (starting at firmware version 5.2) bluetooth support including a filetransfer protocol has been added - assuming your SQUID hardware is already equipped with a bluetooth module. For Windows users a tool with a graphical user interface (see SQUID_zGUI Windows Utility) has been developed to simplify the data transfer. 
 
## Downloading Files from github
Follow the links in the software directory until you see the file you would like to download. Then click on the filename and the file opens in the integrated editor/viewer. Now check the page. Either you have a "Download" button at the bottom of the page or on the top right, there is a button called "Raw". If there is a "Download" button (should be for *.BIN files) simply click it. If there is not, click the "Raw" button and the file opens fully. Right click anywhere on the page and select "Save as..."

It will try to save text documents as "*.txt" file. Make sure you keep the correct file name extension like .CFG or .BIN

### Show File Extensions on SDCard

Make sure you turn on "Show file extensions" in Windows Explorer. If you do not turn this on, your SENS.CFG and RTC.CFG may actually be SENS.CFG.TXT and RTC.CFG.TXT without showing itself. Follow [this link](https://support.microsoft.com/en-us/help/865219/how-to-show-or-hide-file-name-extensions-in-windows-explorer) to the official Microsoft instructions. An easy way to tell: if your SDCard contains files "DATA0001", "DATA0003" etc and not "DATA0001.TXT" and/or "DATA0003.TXT" then your extensions are not yet showing.


## Updating the Software
To update the software, download the [Latest Version](https://github.com/eawag-squid/SQUID/tree/master/software/mainprograms). The software versions are simply numbered in increments. No fancy software numbering scheme here. Then proceed as follows (capital letters do matter):

1. Remove FIRMWARE.BIN from the SD Card of your SQUID.
2. Copy the new firmware, for example FIRMWARE_SQUID_V5.BIN, to the SD card.
3. Change the filename to FIRMWARE.BIN
4. Put the SD card back into the SQUID
5. Start the SQUID

If you want to use software SQUID V2 or higher, a serial number must be programmed. SQUIDs leaving Eawag are preprpgrammed and no action is necessary. If one is building his own unit check here for programming: [Set the Serial Number](https://github.com/eawag-squid/SQUID/wiki/Software#setting-the-serial-number).

Note: If you use SQUID V2 or higher you may use RTC.CFG to set the [Date and Time](https://github.com/eawag-squid/SQUID/wiki/Software#setting-date-and-time) and SENS_Vx.CFG to set your onboard calibrations.  


## Setting the Serial Number
SQUIDs leaving Eawag are preproprammed and no action is necessary. If you want to use software SQUID V2 or higher, a serial number must be programmed.  If one is building his own unit check here for programming: the respective FIRMWARE.BIN to do that can be downloaded here: [SerialNumbers](https://github.com/eawag-squid/SQUID/tree/master/software/serialnumber).

To set your serial number proceed as follows: (capital letters do matter!)
1. Change the name of FIRMWARE.BIN on the SD card of your SQUID to FIRMWARE.BIN.BACKUP or something you like
2. Download the FIRMWARE_SetSerial_XX-XXX.BIN for your SQUID
2. Change the name of that file to FIRMWARE.BIN
3. Copy the file to the SD card of your SQUID
4. Start the SQUID
5. If successful, the SQUID acknowledges it by issuing two short beeps and the shining of all LEDs green.
6. Remove that FIRMWARE.BIN from the SD card.
7. Put FIRMWARE.BIN.BACKUP back on the SD card and change its name to FIRMWARE.BIN. Alternatively, proceed to [Updating the Software](https://github.com/eawag-squid/SQUID/wiki/Software#updating-the-software)
8. Start the SQUID, it should start executing the previous software

## Setting Date and Time
### SQUID with Bluetooth
When connected to the SQUID using a terminal program, enter service mode by sending at least five times '*'. An menu will appear 
```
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
```
Choose 3 'Set RTC' and follow the instructions.
### SQUID without Bluetooth and Firmware Versions < 5.1
SQUID version V2 and higher is capable of setting the date and time of the onboard realtime clock. To set the RTC, proceed as follows:

1. If you do not already have it on the SD card, download the latest [RTC.CFG](https://github.com/eawag-squid/SQUID/tree/master/software/rtc.cfg) and save it to the SD card of the SQUID

2. Open the RTC.CFG file using a text editor. The text contained in the file is simply:

{"YY":"19","MM":"11","DD":"8","hh":"14","mm":"0","ss":"0","GO":"0"}

3. Set the desired year (YY), month (MM), day (DD), hour (hh), minute (mm), second (ss). Note, that the text file follows the JSON format. There are seven pairs, each consisting of "TAG":"VALUE". The quotation marks and commas must be absolutely correct, otherwise the reading of the CFG file will fail. Only change the "VALUE" and make sure the quotation marks are ok. Set a time one or two minutes in the future and set the "GO" flag to "1".

4. Insert the SD card into the SQUID

5. **10s before the time specified in the RTC.CFG turn on the SQUID** You may need to experiment a bit to have a really precise time setting. I found that not all SQUIDs take the same amount of time to boot. I do not know why. Using 10s has given pretty consistent results with an RTC that is within +/- one or two seconds of the desired time setting. That should be good enough.

6. The "GO" flag inside the RTC.CFG is reset after one pass. Otherwise it would keep setting the time over again with each start. Simply set the "GO" flag to "1" if you would like to make another change to the RTC.



## Setting the Onboard Calibration
SQUID version V2 and higher is capable of setting the onboard calibration. This means instead of only writing the raw values to the data file, it will also print human readable sensor values for temperature in [°C], pH [pH], ORP [mV], and EC [uS/cm] to the file. 

The calibration parameters are stored in the file SENS_Vx.CFG, of which a default calibration (sort of...) can be downloaded [here](https://github.com/eawag-squid/SQUID/tree/master/software/sens.cfg). This file must be present on the SD card for this to work and match with the loaded firmware version. E.g. with firmware version V5.2 and configuration file SENS_V5.CFG must be present. If the file is not found or contains an error, the SQUID simply records the raw values. To check if SENS_Vx.CFG has been read correctly, simply turn on the SQUID for a few measurements points (even if it is not in water) and look at the generated data file. The new header contains the calibration information.

The file content follows the JSON format (details [here](https://github.com/eawag-squid/SQUID/wiki/Software#setting-date-and-time)).

Setting the calibration parameters on the MicroSD card can be done in two different ways. 

### SQUID with Bluetooth
If the SQUID has a Bluetooth interface, calibration is straightforward. Calibration takes place directly via a user menu. For the process standard calibration solutions are required:
* Technical pH buffering solutions for pH 4.00, pH 7.00 and pH 10.00
* Conductivity standard solution 1413 µS/cm at 25°C

For this you have to establish a connection with a terminal program to the SQUID ([see also instructions here](https://github.com/eawag-squid/SQUID/wiki/SQUID-Bluetooth-Connection)). Enter service mode by sending at least five times '*'.
```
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
```
Choose 5 'Calibration menu'.

```
-------------CALIBRATION MENU -------------------------
1: pH4 Calibration
2: pH7 Calibration
3: pH10 Calibration
4: EC Calibration
9: Store data to configuration
0: Quit
--------------------------------------------------------
```

After each calibration step, the new parameters are only stored in the volatile memory. It is therefore important to store these values permanently with the _9: Store data to configuration_ on the MicroSD card.

### SQUID without Bluetooth and Firmware Versions < 5.1
The calibration parameters are determined via measurements and must then be edited and saved on the MicroSD card in the file SENS_Vx.CFG. See detailed information for [pH calibration](https://github.com/eawag-squid/SQUID/wiki/SQUID-Sensors-and-Calibrations#calibrating-the-ph-probes) and for [EC calibration](https://github.com/eawag-squid/SQUID/wiki/SQUID-Sensors-and-Calibrations#ec-calibration-procedure-on-squid-hardware).


<!---The calibration procedures are described in detail in the SQUID Sensors and Calibrations chapter.-->



## Download files (SQUID_zGUI Utility)
### Installing
There are two ways to install the SQUID_zGUI tool on your windows pc:
 - use NSIS Windows installer (download [here](https://github.com/eawag-squid/Squid_zGUI/blob/master/deployment/Squid_zGUISetup.exe))
 - download and unzip the zipped SQUID_zGUI Folder structure [here](https://github.com/eawag-squid/Squid_zGUI/blob/master/deployment/Squid_zGUI.zip)

The installer has been successfully tested under Windows 7 and 10.

### Usage
![EC_calValues](https://github.com/eawag-squid/SQUID/blob/master/img/Squid_ZGUI.png)

The UI is grouped in four control elements:
1) Serial port connection:  
contains all of the necessary control elements to select and open a serial connection on the selected COM port. The list of available ports is updated when the application is started or the refresh button (R) is pressed. When the connection is established the formerly named connect button is repurposed to close the connection again (Disconnect).

2) CFG file send controls:  
consists of a file browser that let's you select a .CFG file and a button to send the file at the path written in the box to the SQUID SD card.

3) Status output:  
prints out enlightening messages hinting at whats going on in the background or if the file transfer was successful...

4) SD file download:  
this control panel contains a list of all files available on the SQUID SD card, a browser to select the directory to place the downloaded files into, a choice between two download modi and OK/Cancel buttons to start the file download. When the "Download selected" mode is active only the files selected in the filelist will be downloaded (multiple selections are possible)


In a first step it's necessary to open a serial port connection to the SQUID device (please make sure that you have followed the instructions [here](https://github.com/eawag-squid/SQUID/wiki/SQUID-Bluetooth-Connection) to pair the SQUID with your computers bluetooth adapter!). Afterwards the available filelist is presented, all buttons are accessible (enabled) and the status output states that the SQUID and tool are ready to transfer files ("SQUID file transfer ready!). After a successful file download (selected or all files) the selected file path containing all the downloaded files is opened.

Remarks:
>If the SPP connection to a SQUID device is opened the SQUID_zGUI tool tries to get the list of available files on the SQUID SD card. This process can take up to 30 seconds - please be patient.

>File downloads can aswell take quite a long time (depending on the number of files and the filesize). As there is no progress bar the only way to get an indication of the download state is to open the file explorer on the download file path. 

>If an opened connection is not closed properly (e.g. computer is locked without disconnecting the COM port or closing the SQUID_zGUI) it's necessary to manually disable and reenable the computers bluetooth connection. This resets the SQUIDS bluetooth module state after approximately 1 minute and it should then be possible to establish a new connection.
