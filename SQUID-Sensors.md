## Temperature Sensor
The temperature is mesured with a PT1000 connected to a full bridge. The measurement range lies between about 0.5°C to 65°C. This sensor is always on. There is no need for special care or storage procedure.

### Calibrating the Thermometer
Turn on the SQUID and make sure it starts measuring - see [Basic Operation](https://github.com/eawag-squid/SQUID/wiki/Introduction-to-the-SQUID#basic-operation-of-the-squid). Put the SQUID into a fluid with a reference thermometer and take a few measurements. For example: get some tap water, which is probably around 12 to 14°C. Recall: 1 measurement takes 10s. Change the temperature to about 50°C by adding some hot water and repeat. Take down the temperature readings of the reference thermometer at both points.

Notice: using ice water for a 0°C reference is not going to work. I cannot guarantee that the sensor will record anything at that temperature. 2°C is probably as low as you may get some signal. Also, too hot it also not good. While nothing will get damaged if you boil the living daylights out of the SQUID (side note: tests confirmed the SQUID does become edible even after prolonged cooking), the temperature signal saturates/reaches the maximum value at around 65°C. So calibration points of about 10°C for the low side and 50°C for the high side are recommended.

Turn off the SQUID and get the data off the MicroSD card. Import the data into your favorite data processing tool (Excel, R, Matlab, Octave...) and calculate your thermometer model.

## pH Sensor
The [pH Electrode](https://hannainst.com/hi73127.html) is from Hanna Instruments. Leave the yellow cap on when not using the SQUID. Inside the yellow cap is a small piece of foam, soak it in 3 mol/l KCl solution before putting it on. Never store the probe in water, never store the probe dry.

To calibrate

### EC Sensor

### ORP Sensor