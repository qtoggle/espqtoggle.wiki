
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

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-shp14/blitzwolf-shp14.jpg)

#### Description

[Blitzwolf SHP14](https://www.blitzwolf.com/BlitzWolf-BW-SHP14-WiFi-Outdoor-Socket-3680W-EU1760W-US-16A-with-Dual-Outlets,-APP-Control,-Voice-Control,-IP44-Waterproof-and-Timer--Schedule-p-490.html) is a smart outdoor power strip, featuring two three remotely controllable sockets.

By default, it runs Tuya proprietary firmware.

#### Configuration

Provisioning configuration name: [`espqtoggle/blitzwolf/shp14`](https://provisioning.qtoggle.io/config/espqtoggle/blitzwolf/shp14.json).

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|1|status LED|active low|
|3|push button|active low|
|5|on/off LED|active low|
|12|relay 1|active high|
|14|relay 2|active high|

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`push_button`|boolean|on/off button, setup button|||
|`led`|boolean|on/off LED|||
|`relay1`|boolean|relay 1|||
|`relay2`|boolean|relay 2|||


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
