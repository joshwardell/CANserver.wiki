# CANserver Manual

CANserver is intended to connect to a CAN network and transmit live data to a microDisplay, but has many more potential uses! It has a powerful ESP32 board with WiFi and Bluetooth and is Arduino programmable.

## Installation

CANserver should be connected to your CAN network with a supplied cable harness. Use the Display Commands wiki to help choose which bus to connect to.

**Tesla 3/Y vehicle bus**

Most Teslas will require a 3rd party OBD harness that plugs behind the center console. Note there are different harnesses for 2018 Model 3, and 2019+ Model Y and 3. Center console harnesses are available at [GPS Tracking America](https://www.gpstrackingamerica.com/product-category/tesla-adapters/) and [E-Mobility (Europe)](https://www.e-mobility-driving-solutions.com/produkt-kategorie/cable/?lang=en). Unplug the car's console harness, plug the OBD adapter harness in between, then plug the CANServer into the ODB harness. The server and cables can be tucked underneath the opening under the console.

**Tesla chassis bus**

The CANserver is designed to plug and play easily under the passenger seat for data on the chassis bus. Raise the seat to full height and look for a small box with a yellow connector. While the car is in Park, squeeze and pull to release the cable from the seat box. Plug it into the CANserver and plug the chassis pass-through cable into the seat box. Use a zip tie etc to mount the CANserver under the seat where it does not interfere with the seat moving. Please confirm this box is present before ordering, it may not be available on all vehicles. If there is a problem with installation, you will get a passenger restraint error on the screen, double check connections.

**[Watch the installation video here](https://www.youtube.com/watch?v=APzs6FwMl2E)**

## Configuration

The CANserver can be setup and configured by connecting to its wifi network with a computer or phone and any web browser. When first connecting, the device will no longer be connected to the internet and may complain, but you can later set up the CANserver to connect to your home wifi and then connect through your home network. If not installed in the car, you can plug the CANserver into any USB charger or port to power it.

**WiFi connection**

1. Power the CANserver via 12v or USB and connect your device to the _CANserver_ wifi SSID with password _JWcanServer2020_
2. Open a web browser and enter the URL _192.168.4.1_
3. You should now see the CANserver status page with build and memory information.
4. There are tabs for setup pages across the top. Select the Network tab.
5. Enter the SSID and password of your home Wifi and select the Save button.
6. After a minute, if needed reload the Network page and the top Status should hopefully show a green Connected and home IP address. Copy that IP.
7. Disconnect from the CANserver wifi and connect to your home wifi.
8. Enter the above IP address and you should now see the Status page of the CANserver through your home wifi

**Display Setup**

The Display Setup tab allows you to enter scripts to control the microDisplays connected to the CANserver. Select the display number from the dropdown, and enter/modify the script for the display in the windows. Scripting uses a subset of Lua so some simple math and programming operations can be performed before generating the string to command the display. See the [Display Scripting Wiki](https://github.com/joshwardell/CANserver/wiki/DisplayScripting) for detailed scripting and examples.

**Analysis Setup**

The Analysis Setup tab allows you to enter the CAN messages and signals for the CANserver to monitor and process. You can manually enter all the parameters for each signal, you can also copy the parameters to an array to be documented elsewhere. At any time you can also paste a signal array into the web page to automatically add the signal. Signals should be obtained from a DBC file.

**Logging**

The CANserver can log all CAN data at full speed to its SD card. Insert a microSD card when the CANserver is powered off then power back on.
Log into the CANserver web interface and select the Logging page. There are two log options:
* rawlog will save ALL can messages to the SD card, and grow in size VERY quickly
* intervallog saves the last of each message once every five seconds, saving space

Logs can be started by checking the log type and selecting Save. If data is received, you should see the file size increase.
Stop logs by unchecking and selecting Save.
Next to each log is a button to download the log over the browser (slow transfer speed is normal) and a button to delete the file.

Log files can be opened by [SavvyCAN](https://www.savvycan.com) (select Candump log format) for analysis or conversion to other log formats such as Vector ASC.

## Hardware overview
![CANserver Hardware](https://github.com/joshwardell/CANserver/raw/master/docs/img/serverfeatures.jpg)

CANserver is based around a common ESP32 board that is powerful and custom programmed with Arduino.

There are three 12v+CAN connections--the left and bottom are hardwired for pass-through, and the top's 12v line is after the power switch. These are designed to support various CAN harnesses, and options should be available for OBDII, Tesla Chassis, DB9, or make your own using the standard SIP pins or XPH connectors.

After the power switch, there is a 7-30v to 5v switching regulator powering the rest of the board.

Next there is a CAN tranceiver, which is pulled high in hardware as shipped to disable transmission for customer confidence that this system can not negatively affect their vehicle. Enabling transmission can be dangerous and the user accepts all responsibility.

There are two configuration resistor pads (these will be jumpers in the future). RIO15 is used to configure as "CANServer2" SSID at startup so that two CANservers can be installed on two different CANbusses simultaneously. The second pad is for future use.

There is space to add your own pushbutton inputs, LED outputs, and I2C connector.


## Arduino flashing, programming, and configuration

**Arduino Setup**

Download and install the Arduino desktop app from https://www.arduino.cc

The board uses the standard Node32S ESP32 Arduino board. 

In Arduino Preferences, add the following to your Board Manager URLs:

    https://dl.espressif.com/dl/package_esp32_index.json

Then under Board Manager, install *esp32 by Espressif Systems*

Under Boards, select Node32S

You may need to install the [Silabs USB drivers](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)

**Flashing firmware**

If you are just flashing the complete firmware over USB, the above setup is enough and we can continue through the terminal/command prompt.

1. Download the `initialflash.bin` file from the [latest release](https://github.com/joshwardell/CANserver/releases/).
2. Open Arduino and plug the ESP32 on the CANserver into USB.
3. Make note of the name of the USB interface to be used below. It is likely `/dev/cu.SLAB_USBtoUART`
4. Exit Arduino and open a Terminal/Command Prompt to the location of your installflash.bin
5. Execute the esptool installed in the Arduino packages directory to upload the bin file. Replace with appropriate esptool version and path, username, and USB port. **! This will erase previous code and settings !**

`/Users/yourname/Library/Arduino15/packages/esp32/tools/esptool_py/2.6.1/esptool --chip esp32 --port "/dev/cu.SLAB_USBtoUART" --baud 921600 --before default_reset --after hard_reset write_flash -z --flash_mode dio --flash_freq 40m --flash_size detect 0x0 initialflash.bin`

6. When you see Connecting... hold down the IO0 button to the right of the USB for a second to start flashing
7. When complete the server should reboot and the blue light should flash slowly

**Libraries**

(To be updated)
The Arduino sketch requires several libraries to compile. Download the zip and install these libraries:

- ESPASyncWebServer from https://github.com/me-no-dev/ESPAsyncWebServer 
- ASyncTCP from https://github.com/me-no-dev/AsyncTCP
- esp32_can from https://github.com/collin80/esp32_can
- can_common from https://github.com/collin80/can_common

**Arduino Programming**

When uploading your program via the USB port, once you see *Connecting...* **you must hold down the IO0 boot button** (to the right of the right of the USB cable) for ~2sec in order to start downloading.

![Uploading](https://github.com/joshwardell/CANserver/raw/master/docs/img/uploadingbutton.png)

## PlatformIO over-the-air programming

This section needs to be updated.

_The code can now also be compiled and uploaded using PlaformIO https://platformio.org_

_In your terminal, insall using_

    _brew install platformio_
 
_The first time you compile you must be internet connected so that it can install the needed libraries._
_Afterwards, first power and connect your computer to the CANserver Wifi, then you can compile and upload new code with terminal command:_

    _pio run --target upload -e node32s_ota_

_PlaformIO can also program over USB. First determine your USB port and update the platformio.ini if neccesary. Run terminal command:_

    _pio run --target upload -e node32s_

_Remember to press the right IO0 button when you see "Connecting..."_

## Developing on the web-based frontend without Arduino/C++

You can start and modify the web-based frontend to CANserver outside of the embedded environment.
Install NodeJS on your system and run `cd ui-devserver && npm i && npm start`.

You can now modify the web-based runtime for the project in `data/html`, `data/css` and `data/js`. The results will be available on `http://localhost:8080`when the development server is restarted. The devserver uses a simplified mock-API that simulates a very basic embedded environment. This is useful if you want to help improve the product but do not have embedded/C++ knowledge.

## FAQ/etc

I laid out the board to accept two common ESP32 modules and to use commonly available parts. A few notes:

- Make sure the ESP32 board is in the rightmost 19 pin sockets (the 20-pin sockets are common stock)
- A leg is purposely bent on the ESP32 board so it does not go into the socket. I found out the hard way that adding a 5v input there for the alternate board power is bad with 3.3V GPIO. (fixed in future rev)
- 5mm LEDs on v1 are pointless as one conflicts with serial TX, and the other already exists on the module. (moved to other IO in future rev)

Sep 21, 2020