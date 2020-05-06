
 * [Device](#device)
     * [Description](#description)
     * [Ports](#ports)
     * [Flash Parameters](#flash-parameters)
 * [Installation](#installation)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-shp8/blitzwolf-shp8.jpg)

#### Description

[Blitzwolf SHP8](https://www.blitzwolf.com/3680W-EU-Wifi-Smart-In-wall-Socket-p-354.html?utm_source=google&utm_medium=cpc_ods&utm_content=arvin&utm_campaign=arvin-bw-sds-b-usukge&utm_design=32&ad_id=379958128070) is an in-wall smart outlet, featuring:

 * one remotely controllable socket
 * power metering

By default, it runs Tuya proprietary firmware.

#### Ports

|Id|Description|GPIO|Active|
|:---:|:---:|:---:|:---:|
|`power_output`|power output control|14|high|
|`button`|on-off/reset button|3|low|
|`active_power`|active power consumption| | |
|`apparent_power`|apparent power consumption| | |
|`power_factor`|power factor| | |
|`energy`|consumed energy| | |
|`voltage`|voltage| | |
|`current`|current| | |
|*not exposed*|Wi-Fi led|13|low|

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
