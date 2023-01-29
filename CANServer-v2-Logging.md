# Firmware v2 Manual

[Manual Root](https://github.com/joshwardell/CANserver/wiki/CANServerManual)

## Logging Screen

The Logging screen allows configuration of the CANServer's onboard SD logging.
For logging to operate a microSD card needs to be inserted into the slot on the CANServer.
If there is an error with the microSD card, or no SD card is inserted the CANServer will no allow logging to be enabled.

### Logging Mode
![Mode](https://github.com/joshwardell/CANserver/raw/main/docs/img/Logging/Mode.png)

There are 4 types of logging that the CANServer supports.
* **None**

  No logging active.
  Nothing will be logged at any time and no data will be written to the SD card.

* **Raw** 
  
  Log all CAN frames from all connected and enabled interfaces.
  All CAN frames that are received by any of the CANServer's enabled interfaces will be logged.\
  The data will be logged in a custom binary format that has been optimized for both speed and size.\
  To decode raw log files you can use [SavvyCAN](https://github.com/collin80/SavvyCAN) that has support for the CANServer binary file format, or you can convert them to a ASC format using a [python script](https://github.com/joshwardell/CANserver/blob/main/tools/python3_module/convertbinarytoasc.py) that is available.

* **Interval** 
  
  Log all CAN frames from all connected and enabled interfaces, but only log a busid/frameid pair at max once per configured interval.  The interval is expressed in milliseconds.

  The same space efficient binary format (that is used for raw logging) is used for this logging mode as well.  And the same tools can work with it.

  The ability to change the logging interval means you can tune the logging system to capture data at the rate you with to maintain the highest resolution for your use case with the lowest file size.

  The logging interval establishes a maximum rate for logging.  Any frames that are received faster then the specified interval are logged at the interval rate.  Any frames that are received slower then the specified interval are logged at their native rate.

  An example of how the logging interval effects data written to the log file is as follows:
  
    | Bus/Frame Pair | Rate on the CAN Bus | 100 ms Interval | 500 ms Interval | 500 ms Interval |
    | :------------- | :----------: | :----------: | :----------: | :----------: |
    | B: 0<br>F: 0x128 | 10 frames/s | 10 frames/s | 2 frames/s | 1 frame/s
    | B: 1<br>F: 0x128 | 20 frames/s | 10 frames/s | 2 frames/s | 1 frame/s
    | B: 0<br>F: 0x045 | 200 frames/s | 10 frames/s | 2 frames/s | 1 frame/s
    | B: 0<br>F: 0x099 | 100 frames/s | 10 frames/s | 2 frames/s | 1 frame/s
    | B: 1<br>F: 0x223 | 2 frames/s | 2 frames/s | 2 frames/s | 1 frame/s
    | B: 1<br>F: 0x445 | 1 frame every 5 seconds | 1 frame every 5 seconds | 1 frame every 5 seconds | 1 frame every 5 seconds

* **Filtered**

  Filtered logging will only log analysis items that have been enabled for logging on the [Analysis]() screen.  Please refer to the manual page for that screen to see how to enable and disable items.

  This log mode uses an ascii format similar to the ASC format.
  It contains a timestamp (as the number of seconds since the Unix Epoch of January 1 1970 UTC if the CANServer has synchronized time, otherwise it is the number of seconds since boot.  With milliseconds represented as the decimal portion of the number), the Analysis Item name, and the decoded value.

  For Example: 0000000002.158,ItemName,value.decimal

  Analysis Items will be logged at the rate they are received.  If you want to log a large number of values using either Raw of Interval logging might be a better option.

### Files Area
![File List](https://github.com/joshwardell/CANserver/raw/main/docs/img/Logging/FileList.png)

The Files area shows some total and free space details about the inserted micro SD card as well as allowing you to re-format the SD card.

Also displayed is the list of log files laid out in a tree.  
Each type of log file is shown and when log files are available in a log type section you can expand the tree by clicking the arrow to the left of the log type header.

Once expanded logs can be deleted (red circle with a line through it) or downloaded (blue downward pointing arrow).  

Logs file names are made up of a initial type identifier prefix (R = Raw, I = Interval, and F = Filtered), then a log file number (that increments continuously till all files are deleted - each time a new log is started the CANServer will select the next available number), and then finally a segment number (the CANServer will split logs at 20MB) and each time a split happens the segment number will increment.

All files with the same type identifier prefix and log file number are part of the same logging session.  The segment number shows the order of the segments.

Binary log files (Raw logs and Interval logs) can be combined after the fact by simply concatenating them together.  

On macos and linux you can do that by using the `cat` command from the command line:
>`cat R_0001-001.log R_0001-002.log > R_0001.log`

On windows you can do that by using the `type` command from the command line:
> `type R_0001-001.log > R_0001.log`<br>
> `type R_0001-002.log >> R_0001.log`

To decode raw or interval log files you can use [SavvyCAN](https://github.com/pyjamasam/SavvyCAN) that has support for the CANServer binary file format, or you can convert them to a ASC format using a [python script](https://github.com/joshwardell/CANserver/tree/main/tools/convertbinarytoasc.py) that is available.


### Quick Logging Control Screen
As of firmware version 2.1 there is a Quick Logging Control Screen that is accessible via a special URL.\

<img src="https://github.com/joshwardell/CANserver/raw/main/docs/img/Logging/Quick-TesLax.png" width="400px">

\
Visiting http://canserver.local/logs/quick you can easily and quickly switch between logging modes.  This URL is accessible from any browser on any device (image above shows the screen being used through [tes•LAX's](https://teslax.app) Web Page feature) that is either connected to the CANServer's internal network  or through the external network connection if that is configured.\
\
The Quick Logging Control Screen also allows easy marking of log files.  By clicking the `Mark` button a mark is added to the log file that can be reviewed at a later time.  This feature is helpful when trying to track down messages and signals that correlate to real world actions.