
 * [Device](#device)
     * [Description](#description)
     * [Ports](#ports)
     * [Flash Parameters](#flash-parameters)
 * [Installation](#installation)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-ss4/blitzwolf-ss4.jpg)

#### Description

[Blitzwolf SS4](https://www.blitzwolf.com/BlitzWolf-BW-SS4-10A-2200W-WIFI-Wireless-Smart-Switch-Controller-One-Gang-2200W-Two-Gang-2200W-Per-Way-with-Single-and-Dual-Control,-APP-Control,-Voice-Control-p-411.html) is a smart switch controller.

By default, it runs Tuya proprietary firmware.

#### Ports

|Id|Description|GPIO|Active|
|:---:|:---:|:---:|:---:|
|`power_output1`|power output 1 control|5|high|
|`power_output2`|power output 2 control|12|high|
|`button`|on-off/reset button|13|low|
|*not exposed*|Wi-Fi led|4|low|

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
