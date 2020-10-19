### Due to recent changes in firmware by Tesla, many may see their microDisplays turn black once they connect.
### There is nothing wrong!

In 2020.40.x, Tesla stopped transmitting the 0x00C UI message that was used to turn off the microDisplays with the center display.

The first three lines of each display script perform this function:

    if (CANServer_getAnalysisVar("DisplayOn") < 1) then
        return "1m t0b1000r"
    end

You may delete these three lines in the display script.

As an alternative, you can have the displays turn off when the driver is not in the seat with these top three lines:

    if (CANServer_getAnalysisVar("VCFRONT_driverPresen") < 1) then
        return "1m t0b1000r"
    end

This requires to add the driverPresent signal on the Anaysis page. Copy the code below and paste on to the anaysis page to add the new signal:

    {
	"n": "VCFRONT_driverPresen",
	"fid": 929,
	"sb": 7,
	"bl": 1,
	"f": 1,
	"so": 0,
	"s": false,
	"bo": true,
	"v": 1
    }

Be sure to press the disk icon to save the new signal.
