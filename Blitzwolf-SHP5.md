
 * [Device](#device)
     * [Description](#description)
     * [Ports](#ports)
     * [Flash Parameters](#flash-parameters)
 * [Installation](#installation)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-shp5/blitzwolf-shp5.jpg)

#### Description

[Blitzwolf SHP5](https://www.blitzwolf.com/BlitzWolf-BW-SHP5-3680W-EU-Wifi-Socket-Smart-Charger-with-Dual-USB-Ports-Compatible-with-French-Standard,-Works-with-Alexa,-Scheduled-Control,-Remote-Control,-Monitor-Power-Use-p-326.html?utm_source=google&utm_medium=cpc_ods&utm_content=arvin&utm_campaign=arvin-bw-sds-b-usukge&utm_design=32&ad_id=379958128070) is a smart socket, featuring:

 * one remotely controllable socket
 * two remotely controllable USB ports
 * power metering

By default, it runs Tuya proprietary firmware.

There's no power management support for this device in the current version of espQToggle.

#### Ports

|Id|Description|GPIO|Active|
|:---:|:---:|:---:|:---:|
|`led`|power output indicator|0|low|
|`usb_output`|usb output control|5|high|
|`power_output`|power output control|14|high|
|`button`|on-off/reset button|16|low|
|`active_power`|active power consumption| | |
|`apparent_power`|apparent power consumption| | |
|`power_factor`|power factor| | |
|`energy`|consumed energy| | |
|`voltage`|voltage| | |
|`current`|current| | |
|*not exposed*|Wi-Fi led|2|low|

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
