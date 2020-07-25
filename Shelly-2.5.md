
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

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/shelly-2.5/shelly-2.5.png)

#### Description

[Shelly 2.5](https://shelly.cloud/products/shelly-25-smart-home-automation-relay/) is a smart Wi-Fi-operated switch, featuring two cannels and power metering. By default, it runs the Shelly proprietary firmware.

There is no power management support in the current espQToggle firmware.

#### Configuration

Provisioning configuration name: [`espqtoggle/shelly/2.5`](https://provisioning.qtoggle.io/config/espqtoggle/shelly/2.5.json).

#### Flash Parameters

 * flash mode: DIO
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|0|status LED|active low|
|4|relay 1|active high|
|5|push button 2|active low|
|13|push button 1|active low|
|15|relay 2|active high|

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`push_button1`|boolean|on/off button 1, setup button|||
|`push_button2`|boolean|on/off button 2|||
|`relay1`|boolean|AC relay 1|||
|`relay2`|boolean|AC relay 2|||
|`button_held`|button_held|button held status|||


## Installation

#### Requirements

 * a [[USB-to-serial adapter|USB-To-Serial-Adapter]]
 * a laptop running Windows, Linux or macOS

#### Procedure

1. :warning: **Do not power the device from mains! Do not connect it to AC at all during this procedure!**
2. Read the [[flashing|Flashing]] instructions and *be prepared* to follow the flashing procedure.
3. Identify the RX, TX, GND, VCC and GPIO0 connectors:
    
    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/shelly-2.5/shelly-2.5-connect.jpg)

4. Ensure the USB-to-serial adapter is **not** plugged into your laptop.
5. Connect the following USB-to-serial adapter wires to their corresponding connectors on the board: RX, TX, GND, VCC and GPIO0.
7. Plug the USB-to-serial adapter into your laptop, effectively powering the ESP chip on the board.
8. Follow the [[flashing|Flashing]] procedure to flash the espQToggle firmware on the ESP chip.
9. Disconnect all wires.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
