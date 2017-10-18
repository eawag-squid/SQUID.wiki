## SQUID Start Sequence
In the software, we first check all the LEDs (blue flicker) and the Buzzer.

## Battery Status
Then we check the battery voltage. If the battery voltage is less that about 3.4 V we stop executing the program any further and display the battery level every 5s. The battery level is indicated by the LEDs like a bar graph. Each LED can take the colors red, yellow, and green. If all LEDs are green, the battery is full. If three are green, the battery is 3/4 full. If three are green and one red, the battery is a bit more than 3/4 full. You get the idea...

## MicroSD Card Status
Currently we are simply checking if the card can be read or not. If the not the following red blinking signal is displayed.

[![IMAGE ALT TEXT](http://img.youtu.be/aCjwDUhUg7c/0.jpg)]
(http://youtu.be/aCjwDUhUg7c "Video Title")


[![Alt text](https://img.youtube.com/vi/aCjwDUhUg7c/0.jpg)](https://www.youtube.com/watch?v=aCjwDUhUg7c)
