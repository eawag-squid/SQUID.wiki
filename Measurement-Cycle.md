The basic measurement cycle is a 5s loop structured as follows:

1. Shine lights and beep, get date and time of measurement cycle start

2. Measure temperature: This sensor is always on, so just read out the A/D converter. Same deal: take 10 measurements 20 ms apart, average them, that's our raw value.

3. Measure pH: Take 10 measurements 20 ms apart and average them. That's our raw pH value.

4. Measure ORP: Take 10 measurements 20 ms apart and average them. That's our raw ORP value. 

5. Measure EC: We measure EC at 40 kHz in the form of a complex impedance. Real am imaginary parts are our raw EC values. Taking into account internal gain factors, the cell constant of the sensor and the temperature, the conductivity is then determined.

6. Save data point to MicroSD card

7. Put the SQUID to sleep to save battery, the integrated real-time clock wakes the system up just in time to start the next cycle.
