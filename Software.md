SQUIDs leaving here are setup such that upon start, the booting software looks for a file with the name "FIRMWARE.BIN" on the SD card. This provides us an easy way to update and/or change the software for you, even if you don't have a programming device.

If FIRMWARE.BIN is found on the SD card it reads it and saves it to its program memory. So now if you remove FIRMWARE.BIN it will still execute the last FIRMWARE.BIN it found and saved on its internal memory.

## Setting the Serial Number
SQUIDs labelled with serial numbers 17-001 through 17-006 do not have the serial number set on the internal permanent memory. I only figured out how to do that after they already shipped. However, the respective FIRMWARE.BIN to do that can be downloaded here: [SerialNumbers](https://github.com/eawag-squid/SQUID/tree/master/software/serialnumber).

**If you want to use the software "SQUID V2", you must set the serial number first. I cannot guarantee it will work if you do not set it.**

To set your serial number proceed as follows: (capital letters do matter!)
1. Change the name of FIRMWARE.BIN on the SD card of your SQUID to FIRMWARE.BIN.BACKUP or something you like
2. Download the FIRMWARE_SetSerial_XX-XXX.BIN for your SQUID
2. Change the name of that file to FIRMWARE.BIN
3. Copy the file to the SD card of your SQUID
4. Start the SQUID
5. If successful, the SQUID acknowledges it by issuing two short beeps and the shining of all LEDs green.
6. Remove that FIRMWARE.BIN from the SD card.
7. Put FIRMWARE.BIN.BACKUP back on the SD card and change its name to FIRMWARE.BIN
8. Start the SQUID, it should start executing the previous software







