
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

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-shp5/blitzwolf-shp5.jpg)

#### Description

[Blitzwolf SHP5](https://www.blitzwolf.com/BlitzWolf-BW-SHP5-3680W-EU-Wifi-Socket-Smart-Charger-with-Dual-USB-Ports-Compatible-with-French-Standard,-Works-with-Alexa,-Scheduled-Control,-Remote-Control,-Monitor-Power-Use-p-326.html?utm_source=google&utm_medium=cpc_ods&utm_content=arvin&utm_campaign=arvin-bw-sds-b-usukge&utm_design=32&ad_id=379958128070) is a smart socket, featuring:
 * one remotely controllable socket
 * two remotely controllable USB ports
 * power metering

By default, it runs Tuya proprietary firmware.

There's no power management support for this device in the current version of espQToggle.

#### Configuration

Provisioning configuration name: [`espqtoggle/blitzwolf/shp5`](https://provisioning.qtoggle.io/config/espqtoggle/blitzwolf/shp5.json).

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|2|status LED|active low|
|5|relay|active high|
|16|push button|active low|

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`push_button`|boolean|on/off button, setup button|||
|`led`|boolean|on/off LED|||
|`relay`|boolean|AC relay|||
|`usb_relay`|boolean|USB relay|||


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
