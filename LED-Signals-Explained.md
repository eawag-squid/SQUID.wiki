## SQUID Start Sequence
We first check all the LEDs (blue flicker) and the buzzer. That's all.

## Battery Status
Then we check the battery voltage. If the battery voltage is less that about 3.4 V we stop executing the program any further and display the battery level every 5s. The battery level is indicated by the LEDs like a bar graph. Each LED can take the colors red, yellow, and green. If all LEDs are green, the battery is full. If three are green, the battery is 3/4 full. If three are green and one red, the battery is a bit more than 3/4 full. You get the idea...

Notice, however, that we do not stop recording if the battery goes low.

## MicroSD Card Status
Currently we are simply checking if the card can be read or not. If the not, the following red blinking signal is displayed.

[![SQUID No SDCard Signal](https://img.youtube.com/vi/aCjwDUhUg7c/0.jpg)](https://www.youtube.com/watch?v=aCjwDUhUg7c)

(Click on image to watch)

## EC Sensor Status
The electrical conductivity sensor is connected the system through an I2C bus. If the connector to the EC board (the solitary board on the other side of the battery) is not seated correctly the EC board may not respond properly and the following error signal is displayed.

[![SQUID No SDCard Signal](https://img.youtube.com/vi/G70iaYVKBXw/0.jpg)](https://www.youtube.com/watch?v=G70iaYVKBXw)

(Click on image to watch)

If none of these signals show up, then the SQUID start recording data.