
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

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-ss1/blitzwolf-ss1.jpg)

#### Description

[Blitzwolf SS1](https://www.blitzwolf.com/BlitzWolf-BW-SS1-WiFi-Smart-Switch-Controller-15A3300W-Maximum-Load-with-Remote-Control,-Timer,-Voice-Control,-State-Feedback-and-Device-Sharing-p-359.html) is a smart switch controller.

By default, it runs Tuya proprietary firmware.

#### Configuration

Provisioning configuration name: [`espqtoggle/blitzwolf/ss1`](https://provisioning.qtoggle.io/config/espqtoggle/blitzwolf/ss1.json).

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|4|status LED|active low|
|5|relay|active high|
|13|push button|active low|

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`push_button`|boolean|on/off button, setup button|||
|`relay`|boolean|AC relay|||


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
