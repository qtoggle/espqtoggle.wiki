
 * [Device](#device)
     * [Description](#description)
     * [Ports](#ports)
     * [Flash Parameters](#flash-parameters)
 * [Installation](#installation)
     * [Requirements](#requirements)
     * [Procedure](#procedure)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-slampher/sonoff-slampher.jpg)

#### Description

[Sonoff Slampher](https://www.itead.cc/slampher.html) is a smart light bulb holder.

By default, it runs Sonoff proprietary firmware.

#### Ports

|Id|Description|GPIO|Active|
|:---:|:---:|:---:|:---:|
|`power_output`|power output control|12|high|
|`button`|on-off/reset button|0|low|

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz


## Installation

#### Requirements

 * a philips screwdriver
 * a soldering tool with accessories
 * a set of wires to be temporarily soldered onto the board
 * a [[USB-to-serial adapter|USB-To-Serial-Adapter]]
 * a laptop running Windows, Linux or macOS

#### Procedure

1. :warning: **Do not power the device from mains! Do not connect it to AC at all during this procedure!**
2. Read the [[flashing|Flashing]] instructions and *be prepared* to follow the flashing procedure.
3. Open the device by unscrewing the screws:

    !!! photo !!!

4. Take out the board and identify the RX, TX, GND and VCC pads:
    
    !!! photo !!!

5. Solder a wire on each of the four pads.
6. Ensure the USB-to-serial adapter is **not** plugged into your laptop.
7. Connect the following USB-to-serial adapter wires to their corresponding wires soldered on the board: RX, TX, GND and VCC.
8. Ensure device will boot into bootloader mode by pressing and holding the button on the device.
9. Plug the USB-to-serial adapter into your laptop, effectively powering the ESP chip on the board.
10. You can now release the button.
11. Follow the [[flashing|Flashing]] procedure to flash the espQToggle firmware on the ESP chip.
12. Disconnect all wires and reassemble the device.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
