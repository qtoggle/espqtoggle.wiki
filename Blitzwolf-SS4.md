
 * [Device](#device)
     * [Description](#description)
     * [Configuration](#configuration)
     * [Flash Parameters](#flash-parameters)
     * [Pins](#pins)
     * [Ports](#ports)
 * [Installation](#installation)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-ss4/blitzwolf-ss4.jpg)

#### Description

[Blitzwolf SS4](https://www.blitzwolf.com/BlitzWolf-BW-SS4-10A-2200W-WIFI-Wireless-Smart-Switch-Controller-One-Gang-2200W-Two-Gang-2200W-Per-Way-with-Single-and-Dual-Control,-APP-Control,-Voice-Control-p-411.html) is a smart switch controller.

By default, it runs Tuya proprietary firmware.

#### Configuration

Provisioning configuration name: [`espqtoggle/blitzwolf/ss4`](https://provisioning.qtoggle.io/config/espqtoggle/blitzwolf/ss4.json).

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|4|status LED|active low|
|5|relay 1|active high|
|12|relay 2|active high|
|13|push button|active low|

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`push_button`|boolean|on/off button, setup button|||
|`relay1`|boolean|AC relay 1|||
|`relay2`|boolean|AC relay 2|||


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
