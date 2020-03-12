
 * [Device](#device)
     * [Description](#description)
     * [Ports](#ports)
     * [Flash Parameters](#flash-parameters)
 * [Installation](#installation)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/zmai-90/zmai-90.jpg)

#### Description

[ZMAi-90](https://www.ifreeq.cn/product-page/zmai-90-tuya-wi-fi-smart-electricity-meter), also known as WDS688, is a is a single-phase DIN rail smart power meter.

By default, it runs Tuya proprietary firmware.

#### Ports

|Id|Description|GPIO|Active|
|:---:|:---:|:---:|:---:|
|`power_output`|power output control|12|high|
|`button`|reset button|13|low|
|`energy`|V9821 energy| | |
|`voltage`|V9821 voltage| | |
|`current`|V9821 current| | |
|`frequency`|V9821 frequency| | |
|`active_power`|V9821 active power| | |
|`reactive_power`|V9821 reactive power| | |
|`apparent_power`|V9821 apparent power| | |
|`power_factor`|V9821 power factor| | |
|*not exposed*|Wi-Fi led|4|low|

#### Flash Parameters

 * flash mode: DIO
 * flash frequency: 40MHz


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
