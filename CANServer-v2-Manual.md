# Welcome to the CANServer v2 Manual!

CANServer is intended to connect to a CAN network and transmit live data to a microDisplay or app and log to an SD card. While initially developed for Teslas, the CANServer can be used with nearly any CAN network and most modern automobiles.

## Installation

TDB

## Configuration

The CANServer can be setup and configured by connecting to its wifi network with a computer or phone and any web browser. When first connecting, your device will no longer be connected to the internet and may complain, but you can later set up the CANServer to connect to your home wifi and then connect through your home network. If not installed in the car, you can plug the CANServer into any USB charger or port to power it with a microUSB cable.

## WebUI
- [Status](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Status) -- The status tab displays information about the current state of the CANServer.
- [Scripting](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Scripting) -- The scripting tab allows you to build a script to react to values and control what is displayed on displays as well as the onboard IO
- [Network](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Network) -- The networking tab allows configuration of both the internal and external wireless networks
- [Analysis](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Analysis) -- The analysis tab allows to enter CAN messages and signals for the CANServer to monitor and process
- [Logging](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Logging) -- The logging tab allows configuration of logging to an inserted SD card
- [Settings](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Settings) -- The settings tab is where CAN interface to bus configuration can be set, as well as onboard IO settings and time synchronization details

## Hardware overview

CANServer is based around a powerful common ESP32 board and has hardware to run off automotive 12 volts, a CAN network tranceiver (configured to only receive for safety), connectors for various CAN connections, and a microSD card slot. The latest v2 board can optionally support a second CAN bus and read from two busses simultaneously. A power switch disconnects the rest of the CANServer from 12v power (as well as the switched CAN output power). The case is secured with four small phillips screws which can be removed to open and make connections.

[CANServer V2](https://github.com/joshwardell/CANserver/wiki/CANServer-Hardware-v2)

[CANServer V1](https://github.com/joshwardell/CANserver/wiki/CANServer-Hardware-v1)