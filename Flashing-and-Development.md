## CANserver Software flashing, programming, and configuration

**Updating**

Most users can update firmware by uploading files through the web interface.

**UPDATE THIS DOC WITH V2 BUILD AND FLASH INFO**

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
