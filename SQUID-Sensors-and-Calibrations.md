## Temperature Sensor
The temperature is mesured with a PT1000 connected to a full bridge. The measurement range lies between about 0.5°C to 65°C. This sensor is always on. There is no need for special care or storage procedure.

### Calibrating the Thermometer
Turn on the SQUID and make sure it starts measuring - see [Basic Operation](https://github.com/eawag-squid/SQUID/wiki/Introduction-to-the-SQUID#basic-operation-of-the-squid). Put the SQUID into a fluid with a reference thermometer and take a few measurements. For example: get some tap water, which is probably around 12 to 14°C. Recall: 1 measurement takes 10s. Change the temperature to about 50°C by adding some hot water and repeat. Take down the temperature readings of the reference thermometer at both points.

Notice: using ice water for a 0°C reference is not going to work. I cannot guarantee that the sensor will record anything at that temperature. 2°C is probably as low as you may get some signal. Also, too hot it also not good. While nothing will get damaged if you boil the living daylights out of the SQUID (side note: tests confirmed the SQUID does become edible even after prolonged cooking), the temperature signal saturates/reaches the maximum value at around 65°C. So calibration points of about 10°C for the low side and 50°C for the high side are recommended.

Turn off the SQUID and get the data off the MicroSD card. Import the data into your favorite data processing tool (Excel, R, Matlab, Octave...) and calculate your thermometer model.

## Refreshing the pH and ORP Probes with the Fabric Strip
The ORP and pH probes have a tendency to get a bit slow and erratic if they have not been used for a long time, or if they have dried up in storage. The pH probe should always keep its yellow cap on if it is not used and the little piece of sponge in the cap should be kept moist with 3 mol/L KCL solution. If storage solution is not available use pH 4 buffer solution.

Both the ORP and pH probes can be "rejuvenated" by pulling out about 5 mm on the fabric strip visible on the inside of the probe. 

![ORP Before Refresh](https://github.com/eawag-squid/SQUID/blob/master/img/ORP_BeforeRefresh.JPG)

This fabric strip forms a salt bridge serving as a connection to the internal reference electrode. To guarantee the proper function of this connection, the textile strip must be kept moist and clean (free of sticking debris). Using a pair of pointy tweezers *gently* pull on the strip about 5 mm and cut it back if it protrudes. I am writing *gently* because if you don't you will end up verifying - like I did - that the total length of the strip is about 45 mm...

![ORP after refresh](https://github.com/eawag-squid/SQUID/blob/master/img/ORP_AfterRefresh.JPG)