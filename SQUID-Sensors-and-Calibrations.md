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

Notice: using ice water for a 0°C reference may not work. I cannot guarantee that the sensor will record anything at that temperature. 2°C is probably as low as you may get some signal. Also, too hot is not good aswell. While nothing will get damaged if you boil the living daylights out of the SQUID (side note: tests confirmed the SQUID does not become edible even after prolonged cooking), the temperature signal saturates/reaches the maximum value at around 65°C. So calibration points of about 10°C for the low side and 50°C for the high side are recommended.

Turn off the SQUID and get the data off the MicroSD card. Import the data into your favorite data processing tool (Excel, R, Matlab, Octave...) and calculate your thermometer model. In our case we need to get the slope and intercept for our PT1000 type temperature probe.

Example:

The raw value I read from the temperature sensor is, say, 325. To convert that to °C, we simply compute

T = aT*325 + bT

The determined "aT" and "bT" parameters are the (first order) calibration values. With these, the "real" value is calculated as shown below <!---(on the SQUID hardware immediately after recording the raw data)-->:

T = 0.0625*325 + (-2.6254) = 17.7°C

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

With the new calculated slopeTsample from the mV signal, the pH of the sample can be calculated at sample temperature Tsample. A linear relationship is assumed between sample pH and temperature.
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
When you look at the data of the EC probe, you will notice that the SQUID saves two values for each measurement point. That is because our raw signal is the output of an impedance spectrometric measurement using Anaog Devices famous AD5933 integrated circuit. We excite the liquid with a 40 kHz sine wave signal at two different magnitudes, depending on conductivity range. Depending on the conductivity (or actually resistivity in our case) the signal is phase shifted and attenuated. So the output is a complex number consisting of real part and imaginary part. 

<!--- SQUID EC Measurement/Calibration\
FS 05.03.2019 -->

### AD5933 Gain Factor and System Phase

In order to convert the complex DFT output (R, I registers) of the
AD5933 to a more meaningful readout the result needs to be converted to
a complex impedance (Z) using the gain factor (gf) and system phase
(phySys). The following formulae describe the AD5933 Readout conversion.

<!--- $$\text{Magnitude} = \sqrt{R^{2} + I^{2}};\ \ \ \ \ \ Phase = phy(rad) = \ \tan^{- 1}\left( \frac{I}{R} \right)$$ -->

<img src="https://latex.codecogs.com/gif.latex?$$\text{Magnitude}&space;=&space;\sqrt{R^{2}&space;&plus;&space;I^{2}};\&space;\&space;\&space;\&space;\&space;\&space;Phase&space;=&space;phy(rad)&space;=&space;\&space;\tan^{-&space;1}\left(&space;\frac{I}{R}&space;\right)$$" title="$$\text{Magnitude} = \sqrt{R^{2} + I^{2}};\ \ \ \ \ \ Phase = phy(rad) = \ \tan^{- 1}\left( \frac{I}{R} \right)$$" />

A value for the gf is obtained by connecting a known resistor (Zref
preferably with a similar value as the feedback resistor RFB of 470
Ohms) across the measurement bridge and the following equation:

<!--- $$gf = \frac{\left( \frac{1}{Z_{\text{ref}}} \right)}{\text{Magnitude}}$$ -->
<img src="https://latex.codecogs.com/gif.latex?$$gf&space;=&space;\frac{\left(&space;\frac{1}{Z_{\text{ref}}}&space;\right)}{\text{Magnitude}}$$" title="$$gf = \frac{\left( \frac{1}{Z_{\text{ref}}} \right)}{\text{Magnitude}}$$" />

PhySys can be determined by connecting a solely resistive impedance and
calculating the phase. Further a capacitor can be used to check the
phase measurement (-\> the reading should show a phase value of -90
degrees).

<!--- $$Z = \frac{1}{\text{gf}*\text{Magnitude}}*\ e^{i(phy - phySys)}$$ -->
<img src="https://latex.codecogs.com/gif.latex?$$Z&space;=&space;\frac{1}{\text{gf}*\text{Magnitude}}*\&space;e^{i(phy&space;-&space;phySys)}$$" title="$$Z = \frac{1}{\text{gf}*\text{Magnitude}}*\ e^{i(phy - phySys)}$$" />


-   The gf needs to be recalculated if the output excitation voltage or
    the RFB resistor changes.

-   A two point gf linearization is recommended if different output
    frequencies are used.

For an in depth description of the used conversion formulas/gf and
PhySys calculation see the [**AD5933 Datasheet**](https://www.analog.com/media/en/technical-documentation/data-sheets/AD5933.pdf), especially pages 17 to
19.

#### GF Variation between different HW's

![GFtable](https://github.com/eawag-squid/SQUID/blob/master/img/EC_GF_table.PNG)

<!---						 
|            |         | Squid ID   |            |                   |            |
|------------|---------|------------|------------|-------------------|------------|
|            |         | 17-013     | 17-021     | 17-021 + 2nd EC   | 17-019     |
| Vout Range | 2 Vpp   | 0.21842E-6 | 0.21841E-6 | 0.21754E-6        | 0.21749E-6 |
|            |         | -1.1156    | -1.1101    | -1.1146           | -1.1108    |
|            | 0.2 Vpp | 0.47212E-6 | 0.47161E-6 | 0.46882E-6        | 0.47212E-6 |
|            |         | -1.1102    | -1.1046    | -1.1095           | -1.1043    |						
-->
> The table above shows that the gf and PhySys values - determined with
> a 470 ohm fixed resistor as a standard - do not vary a lot between the
> different squid hardware. However, the gf value or different
> excitation voltages changes significantly. From those measurements we
> decided to use a static/"hard coded" gf and PhySys value (mean of the
> above table rows) for all squids, as the variation between the devices
> is negligible.

//hard coded AD5933 calibration values (\[VOUT\_RANGE\_1,
VOUT\_RANGE\_2\])

float gainFactor \[\] = {0.00000021796, 0.00000047117};

float systemPhase \[\] = {-1.1128, -1.1072};

> (see function "bool getEcMeasurement(Configuration cfg, SquidData&
> data)" in EC.cpp)

### AD5933 Range Extension -- Excitation Voltage Range Setup

The measurement of highly conductive solutions (above 2 mS/cm) poses a
challenge as the equivalent resistance is around 110 Ohms. With the
selected RFB resistor value of 470 ohms this leads to the saturation of
the ADC integrated in the AD5933 ic. To extend the measurement range the
excitation voltage range (Vout of the AD5933) was made selectable (see
function "bool AD5933::setVoutRange(byte voutRangeNo)" in AD5933.cpp) .
Available Vout ranges:

\#define CTRL\_VOUT\_RANGE\_1 (0b00000000) //2Vpp - typical

\#define CTRL\_VOUT\_RANGE\_2 (0b00000110) //1Vpp

\#define CTRL\_VOUT\_RANGE\_3 (0b00000100) //0.4Vpp

\#define CTRL\_VOUT\_RANGE\_4 (0b00000010) //0.2Vpp

For now two measurement ranges (CTRL\_VOUT\_RANGE\_1 and
CTRL\_VOUT\_RANGE\_2) with a threshold of Z = 500 Ohm were implemented.
The "getEcMeasurement()" function repeats the measurement with Vout set
to 0.2Vpp (CTRL\_VOUT\_RANGE\_4) if the real part of the sampled
impedance is below the threshold.

### Optimal Measurement Frequency

In order to determine the optimal measurement frequency experiments
using fixed resistors have been conducted. Therefore the AD5933 readout
have been calibrated/converted as described under AD5933 Gain Factor and System Phase. Afterwards 7
resistor values spaced evenly over the whole measurement range have been
selected and measured using a DMM (Fluke 289): Rref = \[250.08, 470,
4.711e3, 9.962e3, 22.084e3, 47.04e3, 100e3\]; %Ohm

![freqOptimization](https://github.com/eawag-squid/SQUID/blob/master/img/EC_freqOptimization.PNG)

The figures above show the comparison between the reference resistor
measurement and the squid EC measurement for each measurement
point/resistor (left plot) and the resulting error in ohms (right
bar-plot) at different excitation frequencies. The closest measurements
to the DMM reference were achieved using a 40 kHz stimulus.\
Remark: This experimentally determined operating frequency doesn't agree
with the conclusion/findings of the ["**Optimal Frequency Range for the
Measurement of A.C. Conductivity in Aqueous Solutions**"](https://ieeexplore.ieee.org/document/848840) paper.

### EC Measurement / Conversion from Impedance to Conductance

Based on the impedance measurement of the AD5933 the conductance can be
calculated with the following equation:

<!--- $$\text{EC}\ \left\lbrack \frac{S}{\text{cm}} \right\rbrack = \frac{1}{Re(\mathbf{Z})}*\ \mathbf{\text{kCell}}*\frac{1}{\left( 1 + \left( \frac{\mathbf{\alpha}}{100} \right)*\left( \mathbf{T} - 25{^\circ}C \right) \right)}$$ -->
<img src="https://latex.codecogs.com/gif.latex?$$\text{EC}\&space;\left\lbrack&space;\frac{S}{\text{cm}}&space;\right\rbrack&space;=&space;\frac{1}{Re(\mathbf{Z})}*\&space;\mathbf{\text{kCell}}*\frac{1}{\left(&space;1&space;&plus;&space;\left(&space;\frac{\mathbf{\alpha}}{100}&space;\right)*\left(&space;\mathbf{T}&space;-&space;25{^\circ}C&space;\right)&space;\right)}$$" title="$$\text{EC}\ \left\lbrack \frac{S}{\text{cm}} \right\rbrack = \frac{1}{Re(\mathbf{Z})}*\ \mathbf{\text{kCell}}*\frac{1}{\left( 1 + \left( \frac{\mathbf{\alpha}}{100} \right)*\left( \mathbf{T} - 25{^\circ}C \right) \right)}$$" />

Measured variables:


-   Z: Impedance (respectively the measured resistance) in Ohm
-   T: Temperature measurement of the Squid PT1000 in °C

Constants:

-   kCell: Cell constant of the used EC probe (in the squid case: single
    electrodes HANNA HI73311)\
    Detailed kCell calculation/calibration is described in the following section.
    \[Unit: cm^-1\]

-   α: Temperature compensation factor in X%/°C

Source: ["**CONDUCTIVITY THEORY AND MEASUREMENT**"](https://iccontrols.com/wp-content/uploads/art-4-1_conductivity_theory_and_measurement.pdf), page 1

### Cell Constant Calculation / EC-Probe Calibration

For the calculation of the cell constant an approach using a solution
with a known conductivity (reference measurement or standard) and the
equation from previous section shows promising results (in comparison to a
mechanical analysis of the electrode).

<!--- $$\mathbf{\text{kCell}} = EC*\ \text{Re}\left( \mathbf{Z} \right)*\ \left( 1 + \left( \frac{\mathbf{\alpha}}{100} \right)*\left( \mathbf{T} - 25{^\circ}C \right) \right)$$ -->
<img src="https://latex.codecogs.com/gif.latex?$$\mathbf{\text{kCell}}&space;=&space;EC*\&space;\text{Re}\left(&space;\mathbf{Z}&space;\right)*\&space;\left(&space;1&space;&plus;&space;\left(&space;\frac{\mathbf{\alpha}}{100}&space;\right)*\left(&space;\mathbf{T}&space;-&space;25{^\circ}C&space;\right)&space;\right)$$" title="$$\mathbf{\text{kCell}} = EC*\ \text{Re}\left( \mathbf{Z} \right)*\ \left( 1 + \left( \frac{\mathbf{\alpha}}{100} \right)*\left( \mathbf{T} - 25{^\circ}C \right) \right)$$" />

<!--- $= \text{ecCalRef}*\ \text{ecCalRawValue}*\ \left( 1 + \left( \frac{\text{ecCalTalpha}}{100} \right)*\left( \text{ecCalT\ } - 25{^\circ}C \right) \right)\ $ -->
<img src="https://latex.codecogs.com/gif.latex?$$=&space;\text{ecCalRef}*\&space;\text{ecCalRawValue}*\&space;\left(&space;1&space;&plus;&space;\left(&space;\frac{\text{ecCalTalpha}}{100}&space;\right)*\left(&space;\text{ecCalT\&space;}&space;-&space;25{^\circ}C&space;\right)&space;\right)\&space;$$" title="$$= \text{ecCalRef}*\ \text{ecCalRawValue}*\ \left( 1 + \left( \frac{\text{ecCalTalpha}}{100} \right)*\left( \text{ecCalT\ } - 25{^\circ}C \right) \right)\ $$" />

The cell constant will be calculated in the initialization routine of
the EC.cpp ("bool initializeEC( Configuration cfg, SquidData& data )")
using the four EC calibration values stored on the SD card.

Remarks:

-   A calibration for one point (one known conductivity standard) is
    sufficient.

-   The third term can be disregarded when the conductivity of the
    solution for the actual temperature is known/determined with a
    reference measurement without temperature compensation.

### EC Calibration procedure on Squid Hardware

The EC Calibration consists of four steps: performing a reference
measurement of the solution, putting the squid in the reference
solution, getting the Squid impedance values and writing all the
gathered parameters to the SENS\_V5.CFG text file contained on the Squid
SD card.

1)  Get the conductivity value at the actual (measured) temperature of
    the conductivity standard solution (either by using the
    specification table of the solution or by using a reference
    measurement with a calibrated conductivity meter). (Note the
    conductivity value and the temperature!)

2)  Submerse the Squid EC probe fully in the liquid and make sure that
    there are no air bubbles between the electrodes/the distance to the
    beaker wall is at least 1 cm and switch on the device. Wait until
    the collection of 5 to 10 samples is finished (approximately 0.5 to
    1 minute).

3)  Eject the Squid SD Card, open the latest data logfile in a text
    editor and collect each first entry of the\
    ECraw array (this is the real part of the measured impedance --
    highlighted below):

    \"Time\": \"2019-02-26 10:01:48\" , \"Traw\": 352 , \"T\": 26.09 ,
    \"ECraw\": \[575.4044189, -11.4383840\] , \"ec\":
    0.0013729\<\\r\>\<\\n\>

    Eventually it makes sense to calculate the mean/median value over
    the acquired samples.

4)  Open the SENS\_V5.CFG text file and paste/add the gathered
    parameters:

    ![EC_calValues](https://github.com/eawag-squid/SQUID/blob/master/img/EC_calValues.PNG)
    <!--- \"ecCalRef\" :\"0.001372\", \"ecCalRawValue\" :\"575.06\",
    \"ecCalT\" :\"25.0\", \"ecCalTalpha\" :\"2.0\" -->

    Leave the yellow highlighted values as they are (with an ecCalT
    value of 25° C the temperature compensation term of the kcell
    calculation will have no effect and an alpha of 2% is a good
    approximation of the temperature compensation factor for different
    substances like acids, bases, salts or neutral water).

### Reference Measurement

For the reference measurement the following three steps (including
calibrations) have been performed:

1.  Calibration of Reference Measurement Device (WTW Multi 3630 IDS)
    using a conductivity standard solution (Hanna HI7031, 1413uS/cm
    \@25° C). The WTW calibration has been done at room temperature
    \~23°C.

2.  Squid kCell calibration:\
    Has been done using the "kCell\_Calibration.m" octave script.\
    WTW Conductivity measurement mode was set to show the actual
    conductivity value without temperature compensation.\
    For the calibration the temperature compensation term of the
    equation was not evaluated.\
    The calculated cell constant has then been flashed to the Squid
    hardware using Atmel Studio 8 (now the kCell gets calculated during the initialization phase of the squid and it's not 
    necessary to flash it anymore).

3.  Reference measurement Squid vs. WTW.\
    Starting at Nanopure Water with very low conductivity (should be
    18.2 MOhm -- cm, measured: \~1.4uS/cm with WTW) we repeatedly added a few drops
    of 3m KCL Solution, mixed the liquid and collected the following
    data points:

![EC_referenceMeasurement](https://github.com/eawag-squid/SQUID/blob/master/img/EC_referenceMeasurement.PNG)

For each measurement point the median of 5 Squid EC Samples was
calculated and compared to the reference measurement. (Left Figure:
Reference and Squid Measurement Data for each measurement point, Right
Figure: Correlation between Squid and WTW measurement data.

Liquids that are more conductive than \~6 mS/cm lead to a non-negligible
measurement error of the Squid. This is most likely due to the AD5933
ADC input level being outside its linear range. (This could be addressed
by adjusting the value of the feedback resistor/gain of the current-to
voltage amplifier to extend the measurement range).

