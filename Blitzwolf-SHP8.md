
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

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-shp8/blitzwolf-shp8.jpg)

#### Description

[Blitzwolf SHP8](https://www.blitzwolf.com/3680W-EU-Wifi-Smart-In-wall-Socket-p-354.html?utm_source=google&utm_medium=cpc_ods&utm_content=arvin&utm_campaign=arvin-bw-sds-b-usukge&utm_design=32&ad_id=379958128070) is an in-wall smart outlet, featuring:
 * one remotely controllable socket
 * power metering

By default, it runs Tuya proprietary firmware.

#### Configuration

Provisioning configuration name: [`espqtoggle/blitzwolf/shp8`](https://provisioning.qtoggle.io/config/espqtoggle/blitzwolf/shp8.json).

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|3|push button|active low|
|4|BL0937 CF||
|5|BL0937 CF1||
|12|BL0937 SEL||
|13|status LED|active low|
|14|relay|active high|

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`push_button`|boolean|on/off button, setup button|||
|`relay`|boolean|AC relay|||
|`active_power`|number|active power|W|needs calibration|
|`energy`|number|energy|Wh|needs calibration|
|`current`|number|current|A|needs calibration|
|`voltage`|number|voltage|V|needs calibration|
|`power_calib`|number|power & energy calibration factor|||
|`voltage_calib`|number|voltage calibration factor|||
|`current_calib`|number|current calibration factor|||
|`apparent_power`|number|apparent power|VA||
|`power_factor`|number|power factor|0..100 %||


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
