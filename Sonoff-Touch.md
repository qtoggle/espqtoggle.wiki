
 * [Device](#device)
     * [Description](#description)
     * [Available Models](#available-models)
     * [Ports](#ports)
     * [Flash Parameters](#flash-parameters)
 * [Installation](#installation)
     * [Requirements](#requirements)
     * [Procedure](#procedure)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-touch/sonoff-touch.jpg)

#### Description

[Sonoff Touch](https://www.itead.cc/sonoff-touch.html) is a smart touch lightswitch.

By default, it runs Sonoff proprietary firmware.

#### Available Models

There appears to be a large number of Sonoff Touch models with inconsistent naming. However there are some criteria that may help classifying them:

 * wall switch standard:
     * EU
     * UK
     * US
 * number of channels (gangs):
     * 1 channel
     * 2 channels
     * 3 channels
 * generation:
     * 1st generation (with round touch point indicators)
     * 2nd generation (with square touch point indicators)
 * color:
     * black
     * white

#### Ports

|Id|Description|GPIO|Active|
|:---:|:---:|:---:|:---:|
|`light1`|light 1 control|12|high|
|`light2`|light 2 control|5|high|
|`light3`|light 3 control|4|high|
|`switch1`|touch switch 1/reset button|0|low|
|`switch2`|touch switch 2|9|low|
|`switch3`|touch switch 3|10|low|
|*not exposed*|Wi-Fi led|13|low|

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz


## Installation

#### Requirements

 * a flat screwdriver
 * a [[USB-to-serial adapter|USB-To-Serial-Adapter]]
 * a laptop running Windows, Linux or macOS

#### Procedure

1. :warning: **Do not power the device from mains! Do not connect it to AC at all during this procedure!**
2. Read the [[flashing|Flashing]] instructions and *be prepared* to follow the flashing procedure.
3. Open the device using the flat screwdriver:

    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-touch/sonoff-touch-disassemble.jpg)

4. Take out the board and identify the RX, TX, GND and VCC connectors. The actual placement of the connectors will depend on the device model. The bad news is that, for some models (mostly UK and EU ones), you'll also have to identify a connection to GPIO0 on the board. The good news is that no soldering is needed.
 
    Here are some pictures indicating the position of the 5 connectors above, on some models:
    
    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-touch/sonoff-touch-boards.jpg)

5. Ensure the USB-to-serial adapter is **not** plugged into your laptop.
6. Connect the following USB-to-serial adapter wires to their corresponding connectors on the board: RX, TX, GND and VCC.
7. Ensure device will boot into bootloader mode. Depending on the model, there are two ways: 

     * pressing and holding the button closest to the four connectors (usually US ones with 2 or 3 channels)
     * connecting the second GND wire of your USB-to-serial adapter to the GPIO0 connection identified above

8. Plug the USB-to-serial adapter into your laptop, effectively powering the ESP chip on the board.
9. You can now release the button or disconnect the secondary GND from GPIO0. If the led on the board is off, your board has been booted into bootloader mode.
10. Follow the [[flashing|Flashing]] procedure to flash the espQToggle firmware on the ESP chip.
11. Disconnect all wires and reassemble the device.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
