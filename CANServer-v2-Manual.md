CANServer is intended to connect to a CAN network and transmit live data to a microDisplay or app and log to an SD card. While initially developed for Teslas, the CANServer can be used with nearly any CAN network and most modern automobiles.

## Hardware overview

CANServer is based around a powerful common ESP32 board and has the required hardware to run off automotive 12 volts, a CAN network tranceiver (configured to only receive for safety), connectors for various CAN connections, and a microSD card slot. The latest v2 hardware revision can optionally support a second CAN bus and read from two busses simultaneously. A power switch disconnects the rest of the CANServer from 12v power (as well as the switched CAN output power). The case is secured with four small phillips screws which can be removed to open and make connections.

[CANServer hardware revision v2](https://github.com/joshwardell/CANserver/wiki/CANServer-Hardware-v2)

[CANServer hardware revision v1](https://github.com/joshwardell/CANserver/wiki/CANServer-Hardware-v1)

Firmware v2 is supported on **both** hardware v1 and v2

---

## Firmware Installation

### Upgrading
#### Upgrading from an older firmware v2 release

The CANServer supports upgrading via it's web interface. There are two methods that can be used.  Both are available from the Status page.
1. **Automatic Updates**

    By clicking the "Check for Update" button the CANServer will check for an update from the internet.  For this feature to work you need to be using a browser on a device that has access to both the CANServer **AND** the Internet.  This can be done for example, by connecting to the CANServer's private WiFi network and having a cellular connection at the same time on your phone. Or connecting via through your home network WiFi. 

    The CANServer does **NOT** connect to the internet.  Only the browser on the device you are using to perform the update does.

2. **Manual Updates**

    Manual Updates can be performed by downloading the required files from the [releases](https://github.com/joshwardell/CANserver/releases) section of `Github`.  

    Once you have obtained the files you can then upload them to the CANServer, and it will perform the update.
    
    Manual Updates are made up the following files:
    - `CANServer-OTA.zip` 
      - This is the preferred file to use to perform a manual update. It contains both the firmware and the updated WebUI.

    **or**

    - `CANServer-OTA-Firmware.bin`
      - This is only the firmware.  It is usually better to use the combo update zip file.
    - `CANServer-OTA-WebUI.bin`
      - This is only the WebUI.  It is usually better to use the combo update zip file.
    - `CANServer-OTA-Data.bin`
      - This is only the default analysis items and script.  You can use this if you want to reset things back to the default state.  This file is not included in the combo update zip file.


#### Upgrading from a firmware v1 release

To upgrade from a firmware v1 release you will have to perform a two stage upgrade process and install an "upgrade helper" firmware to move between the firmware v1 release and a firmware v2 release.

From `Github` obtain the `web-firmware.bin` file (this is the first stage upgrade file) - You can find the file [here](https://github.com/joshwardell/CANserver/raw/main/tools/web-firmware.bin)

Then you can upload that file to the CANServer running firmware v1 via the OTA web interface.
Once that update has been applied the CANServer will restart and will be broadcasting a new wireless SSID.

You can then connect to the `CANserver-Upgrade` access point with the password `JWcanServer-Upgrade` (this is a temporary SSID and password, and is only used during this two stage upgrade process)

Once connected to this new wireless network you can then return to the CANServer web page (http://192.168.4.1) and continue with the next stage of upgrading.  
*Be sure to reload the page if you are using the same browser window from the initial step as the CANServer uses the browser cache for performance reasons.  You can ensure that you are loading an uncached version by holding down the `ctrl` (windows/linux) or `command` (macos) key while clicking reload*

Once loaded you should be presented with a page titled `CANServer - v1 to v2 Upgrade`.  At this point you can then use the three Manual Update files (`CANServer-OTA-Firmware.bin`, `CANServer-OTA-WebUI.bin`, `CANServer-OTA-Data.bin` - be sure you select all three of them at the same time) and update to the firmware v2 code.

### Factory Install
If you wish to perform a factory install of the firmware v2 code you can do so by obtaining then `CANServer-USB-Factory.bin` file the [releases](https://github.com/joshwardell/CANserver/releases) section of `Github`.

You can then flash that binary file to the CANServer via USB using either ESPTool (if you have it available) or by using the latest version of nodemcu-pyflasher (https://github.com/marcelstoer/nodemcu-pyflasher).

The `CANServer-USB-Factory.bin` file contains a full flash image for the ESP processor.  It will reset and default all options and erase any and all customizations.

---

## Configuration

The CANServer can be setup and configured by connecting to its WiFi network with a computer or phone and any web browser. 

You can use the following QR code to easily connect to the the CANServer's WiFi network.  Just point your smartphone's camera a the QR code below.

![](https://github.com/joshwardell/CANserver/raw/main/docs/img/WifiQRCode.png)

You can also set up the CANServer to connect to an external WiFi (like your home WiFi) and then connect through that external network. If not installed in the car, you can plug the CANServer into any USB charger or port to power it with a microUSB cable.

An important item to configure after receiving a new CANServer or upgrading from firmware v1 to firmware v2 is to setup `Time Synchronization`.  This can be done through the Settings page in the WebUI.  There are presets to make it easy to configure for a Tesla Model 3/Y or a Model S/X, but if you are using the CANServer with a different vehicle then entering the correct information in the Time Synchronization settings will allow the CANServer to adjust its clock and synchronize based on the vehicle's clock.

### WebUI
- [Status](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Status) -- The status tab displays information about the current state of the CANServer.
- [Scripting](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Scripting) -- The scripting tab allows you to build a script to react to values and control what is displayed on displays as well as the onboard IO
- [Network](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Network) -- The networking tab allows configuration of both the internal and external wireless networks
- [Analysis](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Analysis) -- The analysis tab allows to enter CAN messages and signals for the CANServer to monitor and process
- [Logging](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Logging) -- The logging tab allows configuration of logging to an inserted SD card
- [Settings](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Settings) -- The settings tab is where CAN interface to bus configuration can be set, as well as onboard IO settings and time synchronization details

---

## Internal CAN Frames
The CANServer produces a number of internal status CAN frames that can be consumed both via a network connection or logged into log files when enabled.

Some examples of the data available is the CAN interface data rates, memory statistics, network statistics, and logging statistics.

All CAN frames are tagged with a Bus ID of 15 so they don't interfere with data captured on any of the hardware interfaces.  Both via a network connection or in log files the frames can be identified by this specific Bus ID.

The details of these internal CAN frames can be found in the a DBC file located [here](https://github.com/joshwardell/CANserver/tree/master/tools/CANServer.dbc)