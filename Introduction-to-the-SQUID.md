There are currently two versions of SQUID, one without and one with a built-in Bluetooth modem.

The [Basic Operation](https://github.com/eawag-squid/SQUID/wiki/Introduction-to-the-SQUID#basic-operation-of-the-squid) described below is valid for both versions. Information about [Bluetooth Connection](https://github.com/eawag-squid/SQUID/wiki/SQUID-Bluetooth-Connection) can be found here for setting up and using the Bluetooth radio connection.

## Packing List
The following items are contained in a SQUID set:

- SQUID
- two red plastic balls. Use them to check your sewer section in a first run. Better lose them than the SQUID.
- sensor insertion/removal tool
- USB charger cable
- MicroSD Card (installed in the SQUID)
- small tweezers to fiddle with the MicroSD Card
- MicroSD Card reader to get your data onto your computer
- grey plastic flip-top transport container

![SQUIDPackage](https://github.com/eawag-squid/SQUID/blob/master/img/SQUIDKit.JPG)

## Basic Operation of the SQUID

### Opening and Closing the SQUID
To open and close the SQUID, turn it on its head such that the sensors point up. It's much easier that way because you don't have to fiddle with the o-ring as much. **When you screw the SQUID back together, make sure the o-ring is properly seated in the groove. Some SQUID users have reported "flooded" SQUIDs. The cover must be screwed on really tightly, otherwise you may get water inside. We recommend to regularly check the large O-ring and also the O-rings of the sensors and to take care of them with sealing grease. As sealing grease we recommend KRYTOX GPL 205 (Du Pond) or MOLYKOTE 111 Compound (Dow Corning).**

![SQUID Open](https://github.com/eawag-squid/SQUID/blob/master/img/SQUIDOpen.JPG)

### Turning it on and off
The latest generation of SQUIDs have a built-in magnetic switch. It is located close to the upper window. You can turn on the SQUID by bringing a strong magnet close to the window area. The SQUID can not be switched off with a magnet, you can connect via Bluetooth and switch it off from the user menue or open the SQUID and push the OFF button.

![MagneticOnSwitch](https://github.com/eawag-squid/SQUID/blob/master/img/squid_with_carrier_board_v6.jpg)

Former versions: On the left side of the board stack you will find a small switch that says "on". Just flip it.

![OnSwitch](https://github.com/eawag-squid/SQUID/blob/master/img/OnSwitch.JPG)

**Please make sure that you do not touch the electronics. This is sensitive to static discharge.**

### Getting your data
The MicroSD Card is located at the back of the smallest board of the board stack. That small board is the processor board and the data stored on the back of it. Turn off the SQUID before you try yank out the MicroSD card. Access the card is not ideal, so you may want to use the provided tweezers. The card is of the type "push-push". So push it in, and it pops out half way for you to grab it. Gently pull it out of the card holder.

Insert  the MicroSD card into the provided SD-Card reader and insert it into a USB slot on your computer. You should be able to read the disc right away.

When you are done with the card, gently put it back into the card holder and push all the way until you hear the click.

The new version has a Bluetooth [Bluetooth](https://github.com/eawag-squid/SQUID/wiki/SQUID-Bluetooth-Connection) radio interface. The data files can be read out via this interface without the SQUID having to be switched off, opened and the MicroSD card has to be removed. Please note the separate instructions ([SQUID zGUI Tool](https://github.com/eawag-squid/SQUID/wiki/Software#squid_zgui-windows-utility)).

## Charging the Battery
Opposite the "ON" Switch is a plug for a USB-Mini Connector. Use the supplied USB cable and plug the SQUID into any USB outlet. The red LED in the vicinity of the plug lights up, indicating the battery is charging. 

![Charging](https://github.com/eawag-squid/SQUID/blob/master/img/plugged.JPG)

If the ball is charged fully, the red LED turns of and the green LED lights up, showing that the battery is full. 

![FullyCharged](https://github.com/eawag-squid/SQUID/blob/master/img/fullycharged.JPG)

Notice: if the battery is largely depleted, charging the ball fully takes about 5 to 6 hours. You can always check the charging level by briefly turning the SQUID on. The LEDs will indicate the charge level. For that to be meaningful, you need to unplug the charging cable. Otherwise, it'll just indicate "full" because of the charging voltage.






