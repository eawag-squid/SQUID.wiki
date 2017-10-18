The basic measurement cycle is a 10s loop structured as follows:

1. Shine lights and beep, get date and time of measurement cycle start

2. Measure pH: turn on the pH sensor for 4.5s, then take 10 measurements 20 ms apart and average them. That's our raw pH value. Turn off the pH sensor.

3. Measure temperature: This sensor is always on, so just read out the A/D converter. Same deal: take 10 measurements 20 ms apart, average them, that's our raw value.

4. Measure EC: We measure EC at 3 kHz in the form of complex impedance. So you get two numbers corresponding to the real and imaginar part of the complex measurement. Simple form the magnitude of this vector and you have your raw conductivity value.

5. Measure ORP: Turn on the OPR sensor for 0.5 s, then take 10 measurements 20 ms apart and average them. That's our raw ORP value. Turn off the ORP sensor.

6. Put the SQUID to sleep to save battery, the integrated real-time clock wakes the system up just in time to start the next cycle.
