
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

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-4ch/sonoff-4ch.jpg)

#### Description

[Sonoff 4CH](https://www.itead.cc/sonoff-4ch.html) and [Sonoff 4CH Pro](https://www.itead.cc/sonoff-4ch-pro.html) are 4-channel Wi-Fi smart relay boards.

By default, they run Sonoff proprietary firmware.

The following models are available:
 * 4CH/4CH R2
     * button inputs and relay outputs directly connected to ESP GPIOs
     * 90-250V AC power
     * relays control the L (live) AC power output
 * 4CH Pro/4CH Pro R2
     * inputs and outputs connected through a second MCU
     * supports interlocking, self-locking and inching operating modes
     * also supports 5-24V DC power
     * NO/NC relay outputs available

#### Ports

|Id|Description|GPIO|Active|
|:---:|:---:|:---:|:---:|
|`relay1`|relay 1 control|12|high|
|`relay2`|relay 2 control|5|high|
|`relay3`|relay 3 control|4|high|
|`relay4`|relay 4 control|15|high|
|`button1`|on-off 1/reset button|0|low|
|`button2`|on-off 2|9|low|
|`button3`|on-off 3|10|low|
|`button4`|on-off 4|14|low|
|*not exposed*|Wi-Fi led|13|low|

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz


## Installation

#### Requirements

 * a philips screwdriver
 * a [[USB-to-serial adapter|USB-To-Serial-Adapter]]
 * a laptop running Windows, Linux or macOS

#### Procedure

1. :warning: **Do not power the device from mains! Do not connect it to AC at all during this procedure!**
2. Read the [[flashing|Flashing]] instructions and *be prepared* to follow the flashing procedure.
3. Open the device by unscrewing the 4 screws:

    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-4ch/sonoff-4ch-disassemble.jpg)

4. Take out the board and identify the RX, TX, GND and VCC connectors. For the "Pro" model, also identify the GPIO0 pad:
    
    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-4ch/sonoff-4ch-boards.jpg)

5. Ensure the USB-to-serial adapter is **not** plugged into your laptop.
6. Connect the following USB-to-serial adapter wires to their corresponding connectors on the board: RX, TX, GND and VCC.
7. Ensure device will boot into bootloader mode by:
    
    * 4CH model: pressing and holding L1 button
    * 4CH Pro model: connecting and holding the USB-to-serial adapter second GND wire to the GPIO0 pad

8. Plug the USB-to-serial adapter into your laptop, effectively powering the ESP chip on the board.
9. You can now release the L1 button or disconnect the secondary GND from GPIO0.
10. Follow the [[flashing|Flashing]] procedure to flash the espQToggle firmware on the ESP chip.
11. Disconnect all wires and reassemble the device.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
