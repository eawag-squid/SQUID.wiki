## Sensors
- Temperature Sensor: PT1000 Class B, according to EN60751 2-wire technology, obtained at [SensorShop24](https://www.sensorshop24.de/temperaturfuehler/kabelfuehler/kabelfuehler-solarfuehler-mit-silikon-leitung/kabelfuehler-3-x-30mm-bis-200-c-15df65d/a-11242/) Part number: KS-PT1000-1.0-330-2L

- pH electrode: Hanna Instruments [HI73127](https://hannainst.com/hi73127.html), obtained through Hanna Instruments directly. 

- EC probe: Hanna Instruments [HI73311](https://hannainst.com/hi73311.html), obtained through Hanna Instruments directly. 

- ORP electrode: Hanna Instruments [HI73120](https://hannainst.com/hi73120.html), obtained through Hanna Instruments directly. 

## Thermometer
The temperature is mesured with a PT1000 connected to a full bridge. The measurement range lies between about 0.5°C to 65°C. This sensor is always on. There is no need for special care or storage procedure.

### Calibrating the Thermometer
Turn on the SQUID and make sure it starts measuring - see [Basic Operation](https://github.com/eawag-squid/SQUID/wiki/Introduction-to-the-SQUID#basic-operation-of-the-squid). Put the SQUID into a fluid with a reference thermometer and take a few measurements. For example: get some tap water, which is probably around 12 to 14°C. Recall: 1 measurement takes 10s. Change the temperature to about 50°C by adding some hot water and repeat. Take down the temperature readings of the reference thermometer at both points.

Notice: using ice water for a 0°C reference may not work. I cannot guarantee that the sensor will record anything at that temperature. 2°C is probably as low as you may get some signal. Also, too hot it also not good. While nothing will get damaged if you boil the living daylights out of the SQUID (side note: tests confirmed the SQUID does not become edible even after prolonged cooking), the temperature signal saturates/reaches the maximum value at around 65°C. So calibration points of about 10°C for the low side and 50°C for the high side are recommended.

Turn off the SQUID and get the data off the MicroSD card. Import the data into your favorite data processing tool (Excel, R, Matlab, Octave...) and calculate your thermometer model.

## pH and ORP Probes
Calibrating high-quality pH and ORP probes can already be tricky, let alone the calibration of our "low-cost" devices. Mildly formulated, they have been giving us headaches. A few things however were discovered.

- these low-cost pH probes MUST be stored in 3M KCL solution all the time if not in use for actual measurements. They react very sensitively to less-than-optimal storage conditions. The best results have been achieved by removing the pH probe from the SQUID using the supplied tool and "soaking" the probe in 3M KCL solution over night.

- pH and ORP measurements are sensitive to the measurement cycle. We noticed that the pH and ORP measurements influence each other and therefore, one sensor (e.g. pH) must be turned off before the other (e.g. ORP) can be turned on. When the pH probe is turned back on, it passes through quite a long transient/settling phase of several seconds. We have experimented with various time settings (you can set this time in SENS_V3.CFG (or higher versions). Settling times of at least 15 s for the pH probe (5s for ORP) on a 30 s cycle give much better results than the default 6.5 s (1.5 s for ORP) on the 10 s measurement cycle.


### Calibrating the pH Probes
pH readings on the SQUID depend quite a bit on temperature. And we mean not only the well-known, documented and understood temperature dependence of pH measurements, but a systematic error due to the probe quality and electronics design. Therefore, a 3x3 calibration design (3 temperatures, 3 pH values) was designed. The procedure is a follows:

1. Use a small bucket or large beaker and prepare a solution of roughly pH = 4 using normal tap water. To obtain a solution of roughly pH = 4, I added a few milliliters of sulfuric acid, which I happened to have around. But any acid may work, even lemon juice.

2. Turn on the SQUID and place it inside the container, at the same time start measuring temperature and pH of the solution using a reference device. We use two [HACH HQ40d](https://uk.hach.com/hqd-meters-intellical-probes/hqd-portable-meters/family?productCategoryId=25114273672) handheld devices. One measures pH and ORP, the other one measures pH (for comparison) and EC. They are regularly calibrated using standard calibration buffer solutions for pH, ORP, and EC. Each of these probes measures temperature at the same time which you get for free in the data file. Normal tap water in Switzerland is anywhere between 10 and 14°C, I used that as the low temperature point.

3. After a few minutes (usually at least 10 minutes), increase the temperature of the solution. I used a cheap [water heater](https://siroop.ch/wohnen-haushalt/kuechengeraete/wasserkocher). I poured about half the beaker content into the water heater and heated it up "some" (not too much). Once poured back into the beaker the temperature should be around 25 to 30°C. The pH readings on the reference device should not change much.

4. Repeat step 3 for another temperature step up to about 40 to 45°C. 

At that time I usually stopped the SQUIDs and downloaded the data before restarting at the next pH level. I repeated these measurements for pH 4, 7, 10 and temperatures 10/15°C, 25/30°C, 40/45°. To create a solution of around pH = 10, I used a few milliliters of sodium hydroxide solution. Baking soda may also work, but notice that adding baking soda will increase dramatically the EC. Using this method, I obtained data sets likes these (SQUID serial number 17-022), plotting pH raw counts vs. temperature raw counts:

![pH_17-022](https://github.com/eawag-squid/SQUID/blob/master/img/pH_17-022.png)

The "sideways movement" along the temperature axis is due to the cooling of the beaker contents as it just sits. For this set of data, we can now apply a least-square fit for a model - for example - of the form:

pH(x,y) = p00 + p10 x + p01 y + p20 x^2 + p11 x y + p02 y^2

where 

- x = raw temperature count
- y = raw pH count

Then we obtain something like this:

![17-022_modelled](https://github.com/eawag-squid/SQUID/blob/master/img/pH_17-022_modelled.png)

This is still quite fickle. Because as you can see very quickly, I had to remove quite a bit of the messy transients around the temperature steps for the model to make any sense at all.

When we then compare the reference measurement with the modelled data for the entire data set, we obtain something like this:

![pH_17-022_modelvsHACH](https://github.com/eawag-squid/SQUID/blob/master/img/pH_17-022_modelvsHACH.png)

Well, it's not entirely "bad". But it's also not great. And certainly not anywhere near the resolution and accuracy we would like to have for a device that is meant to measure minute and slow changes in water parameters in a water package travelling down a sewer pipe.

Nonetheless, we'll keep working on it. If anyone has a great idea how to improve this, I am very open for suggestions.

### Refreshing the pH and ORP Probes with the Fabric Strip
The ORP and pH probes have a tendency to get a bit slow and erratic if they have not been used for a long time, or if they have dried up in storage. The pH probe should always keep its yellow cap on if it is not used and the little piece of sponge in the cap should be kept moist with 3 mol/L KCL solution. If storage solution is not available use pH 4 buffer solution.

Both the ORP and pH probes can be "rejuvenated" by pulling out about 5 mm on the fabric strip visible on the inside of the probe. 

![ORP Before Refresh](https://github.com/eawag-squid/SQUID/blob/master/img/ORP_BeforeRefresh.JPG)

This fabric strip forms a salt bridge serving as a connection to the internal reference electrode. To guarantee the proper function of this connection, the textile strip must be kept moist and clean (free of sticking debris). Using a pair of pointy tweezers *gently* pull on the strip about 5 mm and cut it back if it protrudes. I am writing *gently* because if you don't you will end up verifying - like I did - that the total length of the strip is about 45 mm...

![ORP after refresh](https://github.com/eawag-squid/SQUID/blob/master/img/ORP_AfterRefresh.JPG)

## EC Probe

### Values Generated by the EC Probe
When you look at the data of the EC probe, you will notice that the SQUID saves two values for each measurement point. That is because our raw signal is the output of an impedance spectrometric measurement. That means we excite the liquid with a 3 kHz square wave signal at the full 0 to 3.3 V magnitude. Depending on the conductivity (or actually resistivity in our case) the signal is phase shifted and attenuated. So the output is a complex number consisting of real part and imaginary part. Now the "magnitude" of the measured signal is simply the magnitude of the complex number r = sqrt(Real^2 + Imag^2)  and the phase shift can be computed by theta = tan^-1(Imag/Real).

For most applications, computing the magnitude is plenty good and you can simply correlate the magnitude in a linear fashion with the real conductivity of the solution at the test point.