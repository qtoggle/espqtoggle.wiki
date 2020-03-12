
 * [Device](#device)
     * [Description](#description)
     * [Ports](#ports)
     * [Flash Parameters](#flash-parameters)
 * [Installation](#installation)
     * [Requirements](#requirements)
     * [Procedure](#procedure)
 * [Next Steps](#next-steps)
 
---


## Device

![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-th/sonoff-th.jpg)

#### Description

[Sonoff TH](https://www.itead.cc/sonoff-th.html) is a relay board equipped with temperature and humidity sensor.

Sonoff TH can be paired with the following sensor models:
 * AMS2302 (also known as DHT22), provides temperature and humidity
 * DS18B20 (also known as Dallas 1-wire sensor) provides temperature
 * Si7021 provides temperature and humidity

By default, it runs Sonoff proprietary firmware.

#### Ports

|Id|Description|GPIO|Active|
|:---:|:---:|:---:|:---:|
|`power_output`|power output control|12|high|
|`button`|on-off/reset button|0|low|
|`dht_temperature`|DHT sensor temperature| | |
|`dht_humidity`|DHT sensor humidity| | |
|`dallas_temperature`|Dallas 1-Wire sensor temperature| | |

#### Flash Parameters

 * flash mode: DOUT
 * flash frequency: 40MHz


## Installation

#### Requirements

 * a philips screwdriver
 * a [[USB-to-serial adapter|USB-To-Serial-Adapter]]
 * a laptop running Windows, Linux or macOS

#### Procedure

1. :warning: **Do not power the device from mains! Do not connect it to AC at all during this procedure!**
2. Read the [[flashing|Flashing]] instructions and *be prepared* to follow the flashing procedure.
3. Open the device by unscrewing the screws:

    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-th/sonoff-th-disassemble.jpg)

4. Take out the board and identify the RX, TX, GND and VCC pads:
    
    ![](https://github.com/qtoggle/espqtoggle/wiki/images/devices/sonoff-th/sonoff-th-board.jpg)

5. Ensure the USB-to-serial adapter is **not** plugged into your laptop.
6. Connect the following USB-to-serial adapter wires to their corresponding connectors on the board: RX, TX, GND and VCC.
7. Ensure device will boot into bootloader mode by pressing and holding the button on the device.
8. Plug the USB-to-serial adapter into your laptop, effectively powering the ESP chip on the board.
9. You can now release the button.
10. Follow the [[flashing|Flashing]] procedure to flash the espQToggle firmware on the ESP chip.
11. Disconnect all wires and reassemble the device.


## Next Steps

You can now power your device by connecting it to mains. Follow the [[initial setup|Initial-Setup]] instructions to connect the device to Wi-Fi and add it to your qToggle system.
