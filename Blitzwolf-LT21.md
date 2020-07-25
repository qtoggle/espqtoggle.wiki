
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

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/blitzwolf-lt21/blitzwolf-lt21.jpg)

#### Description

[Blitzwolf LT21](https://www.blitzwolf.com/Blitzwolf-BW-LT21-Smart-Bulb-with-APP-Remote-Control,-16-Million-Colors,-3000K-Color-Temperature,-Adjustable-Brightness,-Voice-Control,-Scenes-Setting-p-379.html) is a smart light bulb, featuring controllable red, green, blue and white color channels.

#### Configuration

Provisioning configuration name: [`espqtoggle/blitzwolf/lt21`](https://provisioning.qtoggle.io/config/espqtoggle/blitzwolf/lt21.json).

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|5|blue PWM||
|12|green PWM||
|14|red PWM||
|15|white PWM||

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`pwm_freq`|number|PWM frequency|0..50000 Hz||
|`red_value`|number|red percent|0..100 %||
|`green_value`|number|green percent|0..100 %||
|`blue_value`|number|blue percent|0..100 %||
|`white_value`|number|white percent|0..100 %||


## Installation

Follow the [[Tuya Convert OS|Tuya-Convert-OS]] procedure.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
