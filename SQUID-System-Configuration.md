With firmware version 5.2 a new menu point **6: System configuration** was introduced.
````
------------------------- MENU -------------------------
1: Start Filemanager
2: Show Version
3: Set date and time (RTC)
4: Reboot and start new data file
5: Sensor calibration menu
6: System configuration
9: Stop and power off
0: Quit
--------------------------------------------------------
````
When you select this menu you get this options:
````
------- SYSTEM CONFIGURATION -------------------------
1: Loop duration
2: Buzzer on/off
3: LED on/off
4: Sampling delay
0: Quit
--------------------------------------------------------
````
## Explanation:
### 1: Loop duration
You can change the repetition rate or measurement loop time within a range between 1 and 60 seconds.
Be aware that the faster you measure the faster the battery is empty. 
For a loop duration of 1 second is is necessary to set the **Sampling delay** to 0. Otherwise the measurement process itself lasts longer than 1 second itself.

### 2: Buzzer on/off
The buzzer can be disabled e.g. to optimize energy consumption

### 3: LED on/off
The LED flashing can be disabled e.g. to optimize energy consumption

### 4: Sampling delay
Measurement values are sampled multiple times and the median value is evaluated. To be less sensitive to external interference, the default sampling interval is set to 20ms. Multi-scanning therefore increases the total measuring time and therefore the shortest loop time can not be achieved. For a loop duration of 1s, the sampling delay must therefore be set to 0.