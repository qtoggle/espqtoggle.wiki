
 * [Device](#device)
     * [Description](#description)
     * [Available Models](#available-models)
     * [Ports](#ports)
     * [Flash Parameters](#flash-parameters)
 * [Installation](#installation)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-ss3/blitzwolf-ss3.jpg)

#### Description

[Blitzwolf SS3](https://www.blitzwolf.com/WIFI-Touch-Remote-Wall-Smart-Switch-p-406.html) is a smart touch lightswitch.

By default, it runs Tuya proprietary firmware.

#### Available Models

 * 1 channel
 * 2 channels
 * 3 channels

#### Ports

|Id|Description|GPIO|Active|
|:---:|:---:|:---:|:---:|
|`light1`|light 1 control|13|high|
|`light2`|light 2 control|4|high|
|`light3`|light 3 control|15|high|
|`switch1`|touch switch 1/reset button|12|low|
|`switch2`|touch switch 2|3|low|
|`switch3`|touch switch 3|5|low|
|*not exposed*|Wi-Fi led|0|low|

#### Flash Parameters

 * flash mode: DIO
 * flash frequency: 40MHz


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
