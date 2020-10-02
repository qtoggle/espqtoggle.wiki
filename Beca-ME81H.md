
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

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/beca-me81h/beca-me81h.jpg)

#### Description

Beca ME81H is a Wi-Fi thermostat. By default, it runs Tuya proprietary firmware.

#### Configuration

Provisioning configuration name: [`espqtoggle/beca/me81h`](https://provisioning.qtoggle.io/config/espqtoggle/beca/me81h.json)

#### Flash Parameters

 * flash mode: QIO
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|0|reset input|active low|
|1|MCU RX||
|3|MCU TX||
|14|status output|active high|

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`power`|boolean|thermostat on/off|||
|`manual`|boolean|auto/manual|||
|`locked`|boolean||||
|`target_temperature`|number||&deg;C||
|`room_temperature`|number||&deg;C||
|`floor_temperature`|number||&deg;C||


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
