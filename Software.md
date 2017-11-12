SQUIDs leaving here are setup such that upon start, the booting software looks for a file with the name "FIRMWARE.BIN" on the SD card. This provides us an easy way to update and/or change the software for you, even if you don't have a programming device.

If FIRMWARE.BIN is found on the SD card it reads it and saves it to its program memory. So now if you remove FIRMWARE.BIN it will still execute the last FIRMWARE.BIN it found and saved on its internal memory.

## Setting the Serial Number
SQUIDs labelled with serial numbers 17-001 through 17-006 do not have the serial number set on the internal permanent memory. I only figured out how to do that after they already shipped. However, the respective FIRMWARE.BIN to do that can be downloaded here: [SerialNumbers](https://github.com/eawag-squid/SQUID/tree/master/software/serialnumber).




