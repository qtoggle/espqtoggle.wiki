
 * [Device](#device)
     * [Description](#description)
     * [Configuration](#configuration)
     * [Flash Parameters](#flash-parameters)
     * [Pins](#pins)
     * [Ports](#ports)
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

#### Configuration

Provisioning configuration name: [`espqtoggle/sonoff/slampher`](https://provisioning.qtoggle.io/config/espqtoggle/sonoff/slampher.json).

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|0|push button|active low|
|12|relay|active high|
|13|status LED|active low|

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`push_button`|boolean|on/off button, setup button|||
|`relay`|boolean|relay|||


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

    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-slampher/sonoff-slampher-disassemble.jpg)

4. Identify the RX, TX, GND and VCC connectors on the board:
    
    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-slampher/sonoff-slampher-board.jpg)

5. Ensure the USB-to-serial adapter is **not** plugged into your laptop.
6. Connect the following USB-to-serial adapter wires to their corresponding wires soldered on the board: RX, TX, GND and VCC.
7. Ensure device will boot into bootloader mode by pressing and holding the button on the device.
8. Plug the USB-to-serial adapter into your laptop, effectively powering the ESP chip on the board.
9. You can now release the button.
10. Follow the [[flashing|Flashing]] procedure to flash the espQToggle firmware on the ESP chip.
11. Disconnect all wires and reassemble the device.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
