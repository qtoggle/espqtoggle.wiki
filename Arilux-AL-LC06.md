
 * [Device](#device)
     * [Description](#description)
     * [Pins](#pins)
     * [Ports](#ports)
     * [Flash Parameters](#flash-parameters)
 * [Installation](#installation)
     * [Requirements](#requirements)
     * [Procedure](#procedure)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/arilux-al-lc06/arilux-al-lc06.jpg)

#### Description

Arilux AL-LC06 is a smart LED strip controller with 6 channels. By default, it runs proprietary firmware.

#### Pins

|Number|Description|Driver|Function|
|:---:|:---:|:---:|:---:|
|14|Red PWM percent|pwm|duty_cycle|
|12|Green PWM percent|pwm|duty_cycle|
|13|Blue PWM percent|pwm|duty_cycle|
|5|Cold white PWM percent|pwm|duty_cycle|
|15|Warm white PWM percent|15|duty_cycle|
|0|On-Off/Reset button|gpio|input_active_low|
|2|Wi-Fi led|gpio|output_active_low|

#### Ports

|Id|Type|Pin|Description|
|:---:|:---:|:---:|:---:|
|`red_value`|number|14|Red percent|
|`green_value`|number|12|Green percent|
|`blue_value`|number|13|Blue percent|
|`cold_white_value`|number|5|Cold white percent|
|`warm_white_value`|number|15|Warm white percent|
|`button`|boolean|0|Reset button, active low|

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz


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
