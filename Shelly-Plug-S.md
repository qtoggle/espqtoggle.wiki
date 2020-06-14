
 * [Device](#device)
     * [Description](#description)
     * [Available Models](#available-models)
     * [Flash Parameters](#flash-parameters)
 * [Installation](#installation)
     * [Requirements](#requirements)
     * [Procedure](#procedure)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/shelly-plug-s/shelly-plug-s.png)

#### Description

[Shelly Plug S](https://shelly.cloud/products/shelly-plug-s-smart-home-automation-device/) is a smart plug, featuring:

 * one remotely controllable socket
 * power metering

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz


## Installation

#### Requirements

 * a [[USB-to-serial adapter|USB-To-Serial-Adapter]]
 * a laptop running Windows, Linux or macOS

#### Procedure

1. :warning: **Do not power the device from mains! Do not connect it to AC at all during this procedure!**
2. Read the [[flashing|Flashing]] instructions and *be prepared* to follow the flashing procedure.
3. Disassemble the device by unscrewing the screw on the back.
4. Identify the RX, TX, GND, VCC and GPIO0:
    
    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/shelly-plug-s/shelly-plug-s-connect.png)

4. Ensure the USB-to-serial adapter is **not** plugged into your laptop.
5. Connect the following USB-to-serial adapter wires to their corresponding connectors on the board: RX, TX, GND, VCC and GPIO0.
7. Plug the USB-to-serial adapter into your laptop, effectively powering the ESP chip on the board.
8. Follow the [[flashing|Flashing]] procedure to flash the espQToggle firmware on the ESP chip.
9. Disconnect all wires.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
