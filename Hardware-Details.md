## Board Revisions
Serial numbers 17-001 through 17-005 are assembled with the following board revisions:
- APMiniMax V2
- CarrierBoard V5
- PH/ORP Board V4
- EC Board V1.2
- Light/Buzzer Board V3

## Known Issues
- APMiniMax V2: separate control of the power supply to peripherals does not work. Use permanent voltage applied to entire board (solder jumper is currently set that way).
- PH/ORP Board V4: Reference voltage on temperature control is set to ground. Temp sensor works fine, but slight waste of resolution because DC component of signal cannot be removed.
