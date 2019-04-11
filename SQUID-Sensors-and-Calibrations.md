**Important: This section is valid for the latest hardware generation and with Firmware V5 or newer.**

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

The very first series still had no galvanic separation between pH and ORP front-end electronics. With the introduction of a new board, this could be corrected and achieve very stable readings.
The pH and ORP sensor signal is amplified by a high-quality instrument amplifier (G<sub>INA</sub>= -6.618 for pH and G<sub>INA</sub>= 1.417 ) and the signal is then digitized with a 16 analog-to-digital converter (ADC). The digital interface to the ADC is then passed through an isolator.
To properly drive the unipolar input of the ADC, a reference voltage added to the bipolar output of the instrumentation amplifier is needed. Via an operational amplifier between the instrument amplifier and the ADC, the sensor signal is amplified by G<sub>signal</sub> = -1.5 and Vref is added. Vref also experiences gain (G<sub>Vref</sub> = 2.5). The reference voltage is also digitized and can then be subtracted in the microcontroller. In order to determine the effective mV input signal of the sensor, the digital raw value in the microcontroller must be recalculated by the gain factor. This gain factor is constant but may include a small offset voltage which can be eliminated by calibration.

<img src="https://latex.codecogs.com/svg.latex?\Large&space;V_{\text{ph|ORP}}=\frac{V_{\text{adc}}-V_{\text{ref}}*G_{\text{Vref}}}{G_{\text{signal}}*G_{\text{INA}}}"  />

Vadc and Vref are the analog voltages and can be calculated from the digital raw values

<img src="https://latex.codecogs.com/svg.latex?\Large&space;V=RAW*\frac{4096}{2^{15}}"  />

* RAW: 	Digital raw value in the range from 0..32768
* 4.096: 	Maximum input voltage range of the ADC


### Calibrating the pH Probes
The calibration of the sensors is done with a three-point calibration and assuming that the sensors are linear between the reference points. From the sensor mV signal the according pH value can be calculated.
At pH 7, the sensor should deliver 0mV. The signal from the sensor, multiplied with a  slope, is added to pH7 and gives the pH value. 

<img src="https://latex.codecogs.com/svg.latex?\Large&space;pH=7+\frac{V_{\text{calValuepH7}}-V_{\text{pH}}}{slope}"  />

The slope is calculated by

<img src="https://latex.codecogs.com/svg.latex?\Large&space;slope=\frac{\Delta{mV}}{\Delta{pH}}"  />

In turn, the pH variation is determined from the difference between the effective pH values of the calibration solutions.

For temperature compensation, an application note from HACH is referenced:

_The temperature coefficient of a sample is normally not known. Therefore no table exists correlating sample pH with temperature, as known from pH buffer solutions. That is why no exact temperature compensation can be made with sample measurements. _
_In order to correct the pH value of a sample to the calibration temperature, the following formula is commonly used in pH meter software._

<img src="https://latex.codecogs.com/svg.latex?\Large&space;slope_{\text{Tsample}}=slope_{\text{Tcal}}*\frac{T_{\text{sample}}+273.15}{T_{\text{cal}}+273.15K}"  />

Where 
* T: 	temperature °C 
* cal:	calibration

With the new calculated slopeT sample from the mV signal, the pH of the sample can be calculated at sample temperature Tsample. A linear relationship is assumed between sample pH and temperature.
For a recalibration, we recommend this procedure:
* The SQUID is switched on and placed for a few minutes in standardized buffer solutions pH4, pH7 and pH10.
* Readout the latest data file from the SD card
Subsequently,
* read the measured mV values ("pHmV", for example 0.173706 if one measures at Buffer pH4) and enter that in SENS_V5.CFG at "pHcal4",
* repeat the same at pH7 and pH10 and replace accordingly with "pHcal7" and "pHcal10"
* enter the measured temperature of the buffer solution at "pHcalT"
IN CASE the buffer solutions are not exactly 4.0, 7.0 or 10.0, you can adjust the effective pH value (reference) at "pHref4", "pHref7", "pHref10"

## ORP calibration

The calibration of the ORP measurement is exactly the same as for the pH. However, the sensor is much simpler and the measuring electronics itself has a maximum error of 1%. Therefore, in most cases a calibration should not be necessary.

## EC Probe

### Values Generated by the EC Probe
When you look at the data of the EC probe, you will notice that the SQUID saves two values for each measurement point. That is because our raw signal is the output of an impedance spectrometric measurement. That means we excite the liquid with a 3 kHz square wave signal at the full 0 to 3.3 V magnitude. Depending on the conductivity (or actually resistivity in our case) the signal is phase shifted and attenuated. So the output is a complex number consisting of real part and imaginary part. Now the "magnitude" of the measured signal is simply the magnitude of the complex number r = sqrt(Real^2 + Imag^2)  and the phase shift can be computed by theta = tan^-1(Imag/Real).

For most applications, computing the magnitude is plenty good and you can simply correlate the magnitude in a linear fashion with the real conductivity of the solution at the test point.