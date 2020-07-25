
 * [Device](#device)
     * [Description](#description)
     * [Configuration](#configuration)
     * [Flash Parameters](#flash-parameters)
     * [Pins](#pins)
     * [Ports](#ports)
 * [Installation](#installation)
     * [Requirements](#requirements)
     * [Procedure](#procedure)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/arilux-al-lc06/arilux-al-lc06.jpg)

#### Description

Arilux AL-LC06 is a smart LED strip controller with 6 channels. By default, it runs proprietary firmware.

#### Configuration

Provisioning configuration name: [`espqtoggle/arilux/al-lc06`](https://provisioning.qtoggle.io/config/espqtoggle/arilux/al-lc06.json).

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz

#### Pins

|Number|Function|Remarks|
|:---:|:---:|:---:|
|0|setup button|active low|
|2|status LED|active low|
|5|cold white PWM||
|12|green PWM||
|13|blue PWM||
|14|red PWM||
|15|warm white PWM||

#### Ports

|Id|Type|Description|Range/Unit|Remarks|
|:---:|:---:|:---:|:---:|:---:|
|`push_button`|boolean|setup button|||
|`pwm_freq`|number|PWM frequency|0..50000 Hz||
|`red_value`|number|red percent|0..100 %||
|`green_value`|number|green percent|0..100 %||
|`blue_value`|number|blue percent|0..100 %||
|`cold_white_value`|number|cold white percent|0..100 %||
|`warm_white_value`|number|warm white percent|0..100 %||


## Installation

#### Requirements

 * a soldering tool with accessories
 * a set of wires to be temporarily soldered onto the board
 * a [[USB-to-serial adapter|USB-To-Serial-Adapter]]
 * a laptop running Windows, Linux or macOS

#### Procedure

1. :warning: **Do not power the device! Do not connect it to the power supply at all during this procedure!**
2. Read the [[flashing|Flashing]] instructions and *be prepared* to follow the flashing procedure.
3. Open the device:

    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/arilux-al-lc06/arilux-al-lc06-disassemble.jpg)

4. Identify the RX, TX, GND and VCC connectors on the board:
    
    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/arilux-al-lc06/arilux-al-lc06-board.jpg)

5. Ensure the USB-to-serial adapter is **not** plugged into your laptop.
6. Connect the following USB-to-serial adapter wires to their corresponding wires soldered on the board: RX, TX, GND and VCC.
7. Ensure device will boot into bootloader mode by pressing and holding the button on the device.
8. Plug the USB-to-serial adapter into your laptop, effectively powering the ESP chip on the board.
9. You can now release the button.
10. Follow the [[flashing|Flashing]] procedure to flash the espQToggle firmware on the ESP chip.
11. Disconnect all wires and reassemble the device.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
