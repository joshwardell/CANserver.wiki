### Due to recent changes in firmware by Tesla, many may see their microDisplays turn black once they connect.
### There is nothing wrong!

In 2020.40.x, Tesla moved the 0x00C UI message that was used to turn off the microDisplays with the center display.

You simply have to update the DisplayOn signal under the Analysis tab to the new message ID.

Log into your CANserver with a web browser, click the Analysis tab, and find the DisplayOn signal.

Change the next field from 0x00C to 0x353 then click the disk icon to the right to save the change.

Displays should work properly again.