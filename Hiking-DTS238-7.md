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

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/hiking-dts238-7/hiking-dts238-7.jpg)

#### Description

DTS238-7 is a three-phase DIN rail smart power meter.

By default, it runs Tuya proprietary firmware.

Only the version marked `Ver.TY` on its front label is supported. It has a TYWE3S (ESP8266) module, and its Tuya MCU uses the same data points as the [[Hiking DDS238-2]]. Other versions (`IVAP`, WISEN, or with a CB3S or WR3 module) are different devices.

The MCU reports a single voltage, current and active power value, not one per phase. Energy is the meter's total.

#### Configuration

Provisioning configuration name: [`espqtoggle/hiking/dts238-7-wifi`](https://provisioning.qtoggle.io/config/espqtoggle/hiking/dts238-7-wifi.json)

#### Flash Parameters

 * flash mode: QIO
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|1|MCU RX||
|3|MCU TX||
|14|status LED|active low|
|16|push button|active low|

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`relay`|boolean|relay|||
|`active_power`|number|active power|W||
|`energy`|number|energy|kWh|total of all phases|
|`voltage`|number|voltage|V||
|`current`|number|current|mA||


## Installation

Try the [[Tuya Convert OS|Tuya-Convert-OS]] procedure first. Newer Tuya firmware versions block it.

If that fails, flash the TYWE3S module using a [[USB-to-serial adapter|USB-To-Serial-Adapter]], with the meter disconnected from mains. The module's `RX` and `TX` pins are wired to the Tuya MCU, which can block the serial connection. If flashing fails because of that, desolder the module and flash it on its own, pulling `GPIO0` to `GND` while booting.

See [[Flashing]] for details.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
