# CANserver Manual

CANserver is intended to connect to a CAN network and transmit live data to a microDisplay or app and log to an SD card. While initalliy developed for Teslas, the CANserver can be used with nearly any CAN network and most modern automobiles.

If you have microDisplays, please read the [microDisplay manual](https://github.com/joshwardell/CANserver/wiki/microDisplayManual) as well.

## Installation

CANserver should be connected to your CAN network with a supplied cable harness and potentially a 3rd party harness. This depends on the car you are connecting to. Use the [Bus Comparison wiki](https://github.com/joshwardell/CANserver/wiki/BusComparison) to help choose which bus to connect to.

**Tesla 3/Y vehicle bus**

Tesla's Vehicle bus has most motor, battery, and power data. Most Teslas will require a 3rd party OBD harness that plugs behind the center console. Note there are different harnesses for 2018 Model 3, and 2019+ Model Y and 3. Center console harnesses are available at [Amazon 2019](https://amzn.to/3dJ74P2) or [2018](https://amzn.to/2Mm6348), [GPS Tracking America](https://www.gpstrackingamerica.com/product-category/tesla-adapters/), [E-Mobility (Europe)](https://www.e-mobility-driving-solutions.com/produkt-kategorie/cable/?lang=en), and [AliExpress](https://www.aliexpress.com/wholesale?&SearchText=tesla+obd). Unplug the car's console harness, plug the OBD adapter harness in between, then plug the CANServer into the OBD harness. The server and cables can be tucked underneath the opening under the console. A dual bus CANserver will have an extra long OBD harness so it can be plugged into chassis under the seat as well.

**Tesla 3/Y chassis bus**

The CANserver is designed to plug and play easily under the passenger seat for data on the chassis bus, which contains some UI and autopilot data. This may not be present in some european vehicles. Raise the seat to full height and look for a small box with a yellow connector. While the car is in Park, squeeze and pull to release the cable from the seat box. Plug it into the CANserver and plug the chassis pass-through cable into the seat box. Use a zip tie etc to mount the CANserver under the seat where it does not interfere with the seat moving. Please confirm this connection is present before ordering. If there is a problem with installation, you will get a passenger restraint error on the screen, double check connections.

**[Watch the installation video here](https://www.youtube.com/watch?v=APzs6FwMl2E)**

**Tesla S/X diagnostic connector**

A custom harness may be available to plug the CANserver into the diagnostic connector in Model S and X vehicles, which contains both vehicle and chassis CAN busses. This is an open connector hidden behind the storage cubby at the front of the center console below the center display. 

**Standard CAN DB9 connection**

The CANserver is available with a standard CAN DB9 connector, with the same pinout as Vector's CAN connections. Pin 2-CANL, 7-CANH, 9-12V, 3-GND, 5-Shield, 1-CANBL, 8-CANBH 

## Configuration

The CANserver can be setup and configured by connecting to its wifi network with a computer or phone and any web browser. When first connecting, your device will no longer be connected to the internet and may complain, but you can later set up the CANserver to connect to your home wifi and then connect through your home network. If not installed in the car, you can plug the CANserver into any USB charger or port to power it with a microUSB cable.

**WiFi connection**

1. Power the CANserver via 12v (check on/off switch) or USB and connect your device to the _CANserver_ wifi SSID with password _JWcanServer2020_
2. Open a web browser and enter the URL _192.168.4.1_
3. You should now see the CANserver status page with build and memory information.
4. There are tabs for setup pages across the top. Select the Network tab.
5. Enter the SSID and password of your home Wifi and select the Save button.
6. After a minute, if needed reload the Network page and the top Status should hopefully show a green Connected and home IP address. Copy that IP.
7. Disconnect from the CANserver wifi and connect to your home wifi.
8. Paste the above IP address and you should now see the Status page of the CANserver through your home wifi

**Scripting**

The Scripting tab allows you to enter scripts to control the microDisplays connected to the CANserver as well as perform other actions. Version 2 of the firmware has one universal script that is run every ~40ms and can control all of the displays. (V1 had separate scripts for each display) Scripting uses a subset of Lua so some simple math and programming operations can be performed before generating the string to command the display. See the [Display Scripting Wiki](https://github.com/joshwardell/CANserver/wiki/DisplayScripting) for detailed scripting and examples.

**Analysis Setup**

The Analysis Setup tab allows you to enter the CAN messages and signals for the CANserver to monitor and process. You can manually enter all the parameters for each signal, you can also copy the parameters to an array to be documented elsewhere. At any time you can also paste a signal array into the web page to automatically add the signal. Signals should be obtained from a DBC file (or ask me).

Each CAN signal parameters include its name, bus, the CAN message ID in hex, start bit, bit length, scale factor, offset, and signage, and endianness (is that a word?). The last received value is shown on the right. You can instead click Force and enter a value, useful for debugging your script or display. Log will add it to an Analysis logfile. Finally there are buttons on the right to copy, save, and delete the signal.

**Logging**

The CANserver can log all CAN data at full speed to its SD card. Insert a microSD card when the CANserver is powered off then power back on.
Log into the CANserver web interface and select the Logging page. There are three log options:
* rawlog will save ALL can messages to the SD card, and grow in size VERY quickly
* intervallog saves the last of each message once per selected interval (like once every 5 seconds), saving space. This is ideal for continuous set & forget logging.
* analysis log saves only the signals checked to log on the Analysis tab

Logs can be started by checking the log type and selecting Save. If data is received, you should see the file size increase.
Stop logs by unchecking and selecting Save.
Next to each log is a button to download the log over the browser (slow transfer speed is normal) and a button to delete the file.

Log files can be opened by [SavvyCAN](https://www.savvycan.com) for analysis or conversion to other log formats such as Vector ASC. You may need our custom-built version of [SavvyCAN with CANserver support](https://github.com/pyjamasam/SavvyCAN/actions).

**Phone Apps**

The CANserver emulates the Panda protocol and can therefore be used instead of a bluetooth OBD adapter with apps that support it such as [TesLAX](https://teslax.app). You must first connect to the CANserver wifi with your phone (as above), then configure the app to connect to 192.168.4.1 with Panda protocol.

## Hardware overview

CANserver is based around a powerful common ESP32 board and has hardware to run off automotive 12 volts, a CAN network tranceiver (configured to only receive for safety), connectors for various CAN connections, and a microSD card slot. The latest v2 board can optionally support a second CANbus and read from two busses simultaneously. A power switch disconnects the rest of the CANserver from 12v power (as well as the switched CAN output power). The case is secured with four small phillips screws which can be removed to open and make connections.

**CANserver V2**

![CANserver V2](https://github.com/joshwardell/CANserver/raw/master/docs/img/server2features.jpg)

Version two of the CANserver board adds support for an optional second CAN bus daughter card, a push/pull microSD slot, 3.3V IO, and various fixes. Make sure the ESP32 board is in the rightmost 19 pin sockets (the 20-pin sockets are common stock). The main CAN bus connector is on the lower left, and is common with the center yellow chassis connector (including 12v power) if present. The secondary CAN bus connector is on the top left, and does not power the board.

**CANserver V1** 

![CANserver V1](https://github.com/joshwardell/CANserver/raw/master/docs/img/serverfeatures.jpg)

The first version of the CANserver board was designed to suport a number of different CAN harnesses and connections, as well as other expansion. There are two configuration resistor pads; RIO15 is used to configure as "CANServer2" SSID at startup so that two CANservers can be installed on two different CANbusses simultaneously. There is space to add your own pushbutton inputs, LED outputs, and I2C connector.

The microSD slot is the older hinge type. It may be easier to remove the ESP32 board. The top metal must be slid inward to unlock, then hinge upward. Place the microSD card in the slot, making sure it is properly aligned. Close the hinge, then slide it back outward to lock.

Note a leg is purposely bent on the ESP32 board so it does not go into the socket. I found out the hard way that adding a 5v input there for the alternate board power is bad with 3.3V GPIO. Make sure the ESP32 board is in the rightmost 19 pin sockets (the 20-pin sockets are common stock)

## Software updates

CANserver softare can be updated easily through its web interface. Download the appropriate OTA .bin files from this Github repo and click update.... (To be completed)

## Development

Please refer to the [Flashing and Development wiki](https://github.com/joshwardell/CANserver/wiki/Flashing-and-Development) for more details on how to build the firmware and flash via USB.

Feb 6, 2021