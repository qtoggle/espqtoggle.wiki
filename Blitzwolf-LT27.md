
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

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-lt27/blitzwolf-lt27.jpg)

#### Description

[Blitzwolf LT27](https://m.blitzwolf.com/BlitzWolfBW-LT27-Wi-Fi-Smart-Bulb-E27-with-APP-Control,-Remote-Control,-Voice-Control,-16-Million-Colors,-2700-6500K-Color-Temperature-and-Timing-Function-p-441.html) is a smart light bulb, featuring controllable red, green, blue, warm white and cold white color channels.

#### Configuration

Provisioning configuration name: [`espqtoggle/blitzwolf/lt27`](https://provisioning.qtoggle.io/config/espqtoggle/blitzwolf/lt27.json).

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|4|warm white PWM||
|5|green PWM||
|12|blue PWM||
|14|cold white PWM||
|15|red PWM||

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`pwm_freq`|number|PWM frequency|0..50000 Hz||
|`red_value`|number|red percent|0..100 %||
|`green_value`|number|green percent|0..100 %||
|`blue_value`|number|blue percent|0..100 %||
|`warm_white_value`|number|warm white percent|0..100 %||
|`cold_white_value`|number|cold white percent|0..100 %||


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
