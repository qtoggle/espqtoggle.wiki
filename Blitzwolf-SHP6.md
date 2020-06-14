
 * [Device](#device)
     * [Description](#description)
     * [Available Models](#available-models)
     * [Ports](#ports)
     * [Flash Parameters](#flash-parameters)
 * [Installation](#installation)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-shp6/blitzwolf-shp6.jpg)

#### Description

[Blitzwolf SHP6](https://www.blitzwolf.com/BlitzWolf-BW-SHP6-2300W-WIFI-Smart-Socket-EU-Plug-Works-with-Alexa-Remote-Control-Time-Switch-Electricity-Monitoring-p-300.html?utm_source=google&utm_medium=cpc_ods&utm_content=arvin&utm_campaign=arvin-bw-sds-b-usukge&utm_design=32&ad_id=379958128070) is a smart plug, featuring:

 * one remotely controllable socket
 * power metering

By default, it runs Tuya proprietary firmware.

#### Available Models

 * 2300W (10A)
 * 3450W (15A)

#### Ports

|Id|Description|GPIO|Active|
|:---:|:---:|:---:|:---:|
|`led`|power output indicator|0|low|
|`power_output`|power output control|15|high|
|`button`|on-off/reset button|13|low|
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
