
 * [Wi-Fi AP Mode](#wi-fi-ap-mode)
     * [Parameters](#parameters)
     * [Configuration](#configuration)
 * [Wi-Fi Client Mode](#wi-fi-client-mode)
 * [Adoption](#adoption)
 * [Provisioning](#provisioning)
 * [Troubleshooting](#troubleshooting)
    * [Enabling AP Mode](#enabling-ap-mode)
    * [Wi-Fi LED](#wi-fi-led)
    * [Factory Reset](#factory-reset)

---


## Wi-Fi AP Mode

### Parameters

When the device is flashed with espQToggle firmware (or after a factory reset), it starts its internal Wi-Fi access point mode with the following parameters:
 * SSID (network name): `esp-XXXXXXXX`, where `XXXXXXXX` is the device serial number
 * PSK (network key): empty, open network
 * IP network: `192.168.5.0/24`
 * own IP address: `192.168.5.1`
 
### Configuration

It acts as a *captive portal* for connected clients, presenting a configuration interface when accessed using a web browser. Use your smart phone to connect to it and follow the instructions.

You'll have to choose/input the Wi-Fi network name (and network key) to which you want your device to connect. Optionally, you can set a manual IP configuration (address, netmask, gateway and DNS server) to your device. Otherwise, it will use DHCP.

After applying the settings, your device will restart in Wi-Fi client mode and will attempt to connect to the configured network.


## Wi-Fi Client Mode

When the device has been supplied Wi-Fi network settings, it will try to connect to the corresponding network indefinitely. Once connected, you should find its IP address. Here are some methods to do that:
 * smart phone apps like Fing to scan your network
 * looking through your router's DHCP leases
 * accessing `esp-XXXXXXXX.local` may work on your local network

Don't try to visit its IP address with a browser, though; in client mode, the device won't display any friendly user interface. You'll need to add it to a hub to actually use it.


## Adoption

Devices running espQToggle will expose the [qToggle API](https://github.com/qtoggle/docs/wiki/API-Specifications). APIs are intended to be used by programs, not users. Use a *hub* running [qToggleServer](https://github.com/qtoggle/qtoggleserver) to adopt it and you'll be able to view its data and/or control it via the hub's app.

Unless you already have a qToggleServer setup, the [Getting Started](https://github.com/qtoggle/qtoggleserver/wiki/Getting-Started) page will help you install one.

Adding your device to the hub should be as easy as entering its URL in the *Devices > Add Device* page, in the [qToggleServer app](https://github.com/qtoggle/qtoggleserver/wiki/Web-App).


## Provisioning

Initially (or after a factory reset), the device needs to be provisioned with the configuration corresponding to its model. This normally happens automatically as soon as the device is connected to the Internet and can download the configuration.

Some devices may come in different models. For example, [Sonoff Touch](https://github.com/qtoggle/espqtoggle/wiki/Sonoff-Touch) has either 1, 2 or 3 channels. For these devices, you'll be able to change its model via the qToggleServer app. Whenever you change a device model, it will download and provision with the corresponding configuration.

If for some reason this does not happen automatically, you can do it yourself from the [qToggleServer app](https://github.com/qtoggle/qtoggleserver/wiki/Web-App), in the *Devices > Your Device > Provisioning* page.


## Troubleshooting

### Enabling AP Mode

If you can't reach your device in your network or you simply want to reconfigure its network settings, you can enable the [Wi-Fi AP mode](#wi-fi-ap-mode).

Just press and hold the device button for about 5 seconds, until the [Wi-Fi LED](#wi-fi-led) starts blinking fast (for devices that have such a LED). If device has more than one button, try all of them, in turn.

To turn off the AP mode, either complete the [network configuration](#configuration) or press and hold the button for another at least 5 seconds, until the LED stops blinking.

### Wi-Fi LED

Most devices are equipped with a LED that indicates the Wi-Fi connection status, as follows:
 * the LED will blink fast while in AP mode
 * when the LED blinks slowly, the device attempts to connect to the Wi-Fi network
 * when the LED is off, the device is connected to the network

### Factory Reset

If you misconfigured your device and you need to bring it back to factory defaults, you can do that by pressing and holding the device button for 20 seconds.

After a factory reset, the device enters the [Wi-Fi AP mode](#wi-fi-ap-mode) and you can start over with the configuration.
