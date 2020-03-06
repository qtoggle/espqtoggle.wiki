
 * [About](#about)
     * [The Firmware](#the-firmware)
     * [Boot Modes](#boot-modes)
     * [Serial Flashing](#serial-flashing)
 * [Requirements](#requirements)
     * [NodeMCU PyFlasher](#nodemcu-pyflasher)
     * [esptool](#esptool)
 * [Procedure](#procedure)
 * [Troubleshooting](#troubleshooting)
     * [Tips](#tips)
     * [Serial Terminal](#serial-terminal)

---


## About

#### The Firmware

Flashing a device refers to downloading a firmware binary file into the flash memory of the device.

Here are a few things that you should know about espQToggle firmware:

 * all versions and models are built to fit within 1MB of flash memory, regardless of device type and actual available flash size
 * it has to be written at flash addess 0x0, since it also contains the boot binary file
 * it contains all required binary files (`boot`, `esp_init_data_default` and both `user1` and `user2` programs)
 * wiping flash memory before writing it is not necessary

If you want to read more on firmware images, see [Firmware Image Format](https://github.com/espressif/esptool/wiki/Firmware-Image-Format) and [2a-esp8266-sdk_getting_started_guide_en.pdf](https://www.espressif.com/sites/default/files/documentation/2a-esp8266-sdk_getting_started_guide_en.pdf), chapter 4 - Flash Maps.

#### Boot Modes

ESP8266/ESP8285 chips can be booted in two modes:

 * In *normal execution mode*, the installed firmware is started and runs as programmed.
 * In *bootloader mode*, also known as *flashing mode*, the flash memory can be read and written using a serial connection.
 
For flashing purposes, we are looking to boot the ESP into *bootloader mode*.

ESP chips have a pin called `GPIO0` (or simply `IO0`) that controls the boot mode. It is by default "pulled high" (that is, connected to VCC through a pull-up resistor) and will determine a normal execution boot.

To boot the ESP chip into bootloader mode, `GPIO0` must be "pulled low" (that is, connected to GND), when powered up. Some devices have a button that does that when pressed. For other devices, you'll need to identify the `GPIO0` pin on the board and temporarily connect a secondary GND wire to it while booting.

If you want to know more about boot modes, see [ESP8266 Boot Mode Selection](https://github.com/espressif/esptool/wiki/ESP8266-Boot-Mode-Selection).

#### Serial Flashing

The actual flashing is done using a a [[USB-to-serial adapter|USB-To-Serial-Adapter]] connected to the device's serial pins and plugged into your laptop's USB port. You'll need to run a flashing tool. See [Requirements](#requirements) below for more details.

While the initial serial baud rate at which the bootloader will talk to your laptop is `74880`, the flashing baud rate can be set to higher values. With `115200` you'll be on the slow but safe side, while with `921600` the flashing may fail. `460800` is usually a good choice.

An ESP device has a specific *flash mode* (i.e. the way in which the flash memory is connected to the chip) and *flash frequency*. Dedicated device pages on this wiki indicate the flash mode and flash frequency for each supported device. When flashing, you need to identify and specify these values correctly, or the device won't boot.


## Requirements

 * a [[USB-to-serial adapter|USB-To-Serial-Adapter]]
 * a laptop running Windows, Linux or macOS

Please read the [[USB-to-serial adapter|USB-To-Serial-Adapter]] page and make sure the adapter has the correct parameters.

Following are some recommended flashing tools, depending on the OS you run on your laptop. These are not the only options, just some recommendations. If you already have a way of flashing ESP chips, it's probably just as good.

#### NodeMCU PyFlasher

[NodeMCU PyFlasher](https://github.com/marcelstoer/nodemcu-pyflasher) is a nice tool intended to (but not restricted to) flash NodeMCU firmware. It is available for all 3 OSes (Windows, Linux and macOS).

For Windows or macOS, head over to their [releases](https://github.com/marcelstoer/nodemcu-pyflasher/releases) page and download the release file for your OS. The Linux version needs [building from source](https://github.com/marcelstoer/nodemcu-pyflasher#build-it-yourself), though. 

When performing the flashing [procedure](#procedure), configure it as follows:

 * allow it to autoselect the serial port
 * use the *NodeMCU firmware* option to select your firmware file
 * select 460800 baud rate
 * set the flash mode to the one indicated under *Flash Parameters* in the dedicated device wiki page
 * tell it not to erase the flash


#### esptool

!!! TODO !!!


## Procedure

1. :warning: **Do not power the device from mains while flashing! Do not connect it to AC at all during this procedure!**
2. Go to the [latest release](https://github.com/qtoggle/espqtoggle/releases/latest) page and download the `firmware.bin` file corresponding to your device. **Make sure you choose the correct firmware**. Flashing the wrong firmware may brick your device!

!!! TODO !!!


## Troubleshooting

#### Tips

If the flashing operation fails, here are some ideas:

 * Try swapping the RX and TX connectors.
 * Reduce the baud rate; 115200 is a safe value.
 * Ensure the device has been booted in bootloader mode. A [serial terminal](#serial-terminal) should display:
 
         ets Jan  8 2013,rst cause: 1, boot mode:(1,6)

    The first value of the boot mode pair will be `1` when device boots in bootloader mode.

 * Ensure that no program other than your flashing tool uses the serial port.
 * Ensure that your USB-to-serial adapter supplies enough current for the device; if your laptop senses that the USB disconnects, it's a sign of reset due to limited current. 
 * Double check the wire connections.
 * Try to reset the device by unplugging and plugging back the USB-to-serial adapter or by reconnecting the VCC wire.

#### Serial Terminal

!!! TODO !!!
