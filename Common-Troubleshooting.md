
### The following are common issues and solutions (hopefully) for them.

***

**Blue screen lights up but no text output when turning on the SV06.**
 * With unit unplugged check to make sure the LCD cable is firmly plugged into port EXP3
 * If the cable is fine, re-flash firmware (see re-flashing section)

*** 
**After Homing the nozzle is not over the center of the bed**
 * The probe should be over the center of the bed, not the nozzle.
 * If the probe is not over the center of the bed, follow the next 3 sections below to see if you are having homing issues with sensor less homing, or an obstruction on the Y axis.

***

**When homing the Y axis doesn't go all the way to the back**
 * Check the cable coming off the back of the bed. Make sure it isn't being pinched by the bed. See the SV06 upgrades section of the wiki for bed strain relief options.

***

**While homing the X or Y axis stops too soon and doesn't reach the hard stop at the left of the frame for the X axis or the back of the unit for the Y axis.**
 * If the Y axis is the problem make sure you look at the problem above this one, and it isn't the bed cable being pinched.
 * First try resetting the EEPROM by going to the Configuration / Advanced / Initialize EEPROM
 * If it persists go to Configuration / Advanced / TMC Drivers / Sensorless Homing and adjust the X or Y value (X if your print head doesn't go all the way to the left of the frame when homing, or Y if the bed doesn't go all the way to the back when homing). Decrease the current value by 5 and re-home. If it persists keep decreasing the value by 5.  Once you get a value that works make sure to go to Configuration / Save Settings so the changes persists
 * If you can't find a value that works try to re-flash the firmware (see reflashing section)

***
 
**While homing their are grinding noises as the print head hits the left of the frame or the bed hits the back of the unit.**

 * Go to Configuration / Advanced / TMC Drivers / Sensorless Homing and adjust the X or Y value (X if your print head grinds on the left of the frame when homing, or Y if the bed grinds in the back when homing). Increase the current value by 5 and re-home. If it persists keep increasing the value by 5.  Once you get a value that works make sure to go to Configuration / Save Settings so the changes persists
 * Try resetting the EEPROM by going to the Configuration / Advanced / Initialize EEPROM
 * If you can't find a value that works and the reset of EEPROM didn't work, try to re-flash the firmware (see re-flashing section)

***

**During a 25 point bed level, the printer is not starting at the front left**
 * Check the above sections on homing to make sure you don't have an abstruction on the Y axis, or the sensor less homing is not working correctly. After a home all, the probe should be at the center of the bed.

***
 
**Flashing or re-flashing firmware**
 * Download your firmware you wish to flash and place it on a 32GB or less microSD card. It must be a FAT32 formatted card. Place the .bin file of the firmware on the SD card. Make sure the card has no other .bin files or is blank. Give the bin file a new random name so it doesn't conflict with the previously flashed name. Just go with something simple like sv06.bin. The bootloader only looks at the first 8 characters or so of the filename, so make sure to keep the name simple. Eject the card from your PC after putting the .bin file on it. With the SV06 turned off, place the SD card in the SD slot and then turn on the SV06. It will take about 10-20 seconds and then the screen should flicker and the new firmware should boot. If not check the following steps.
 * Make sure the downloaded file is on the SD card and has a .bin extension. Try renaming it to something else and keep the .bin on the end. Eject and retry.
 * If it still doesn't work try a different SD card. We have had people who have had to try 3-4 different cards to find one that worked. 
 * Make sure the SD card is formatted FAT32
 * If the only other cards you have are larger than 32GB you can still use them, but you will need to backup whatever is on them, and re-partition with a 32GB or smaller partition and format that FAT32.
 * Some people (like me) haven't had flashing issues, others have struggled with getting a good flash. It seems to be very finicky about the SD card. Stay patient and try multiple cards. 
 * Make sure your OS isn't adding some other extension to the .bin file. It has to have a .bin extension.

***
 
**When I home the printer or various axes move I hear a crunching sound**
 * The bearings on the SV06 seem to be very dry and possibly not lubricated. 
 * [Check out this video by SavageLau on how to go about lubricating X, Y, or Z bearings.](https://www.youtube.com/watch?v=lUvaA4fJWH0)

***

**The part cooling seems inconsistent or needs improvement**
 * Check the upgrades section for fan duct upgrade options

***

**I leveled the bed but the system doesn't seem to be adjusting the Z height based off the bed leveling mesh**
 * Make sure you have the following line in your startup g-code after the G28
 * `M420 S1`
 
***

**I just cant seem to get my bed level enough to get good first layers**
 * This is probably one of the most difficult problems people have with the SV06, here are some things to check
 * Level the X gantry with the bed. You can use the soup can method, if you are using my custom firmware you can use the bed tramming routing to help automated leveling the X axis. [Click here to see that part of my video.](https://youtu.be/JlZqCk2kEy4?t=479)
 * Many have found their frame under the pei sheet is not level. You can check with with a straight edge like a ruler or square.  
 * You can check the 5 screws under the pei sheet. If they are loose you can tighten them and see if it helps
 * If you still see your bed is out of level pretty bad, you can try the nyloc nut or silicon spacer modification. (details to be added for these)
 * I myself did the silicon spacer modification and [bought this silicon tubing](https://www.amazon.com/dp/B00TAEKOFS) and I used [this jig](https://www.printables.com/model/128841-jig-for-silicone-tube-leveling-for-prusa-heatbed) to cut the silicon tubing and replaced the metal spacers with the silicon ones. When you have replaced the metal spacers with these you can screw them down further where needed to level the bed.
 * If you do the silicon tubing make sure you get high temp automotive tubing like I linked above. It is rated at 220C and won't melt when you heat your bed up.
 * Some have checked the metal spacers under the bed frame and found some are different heights than others and used washers or other high temp safe "shims" to level the spacers up. This can level some beds that are barely out of level, but the silicone mod is better for easier adjustments. 

***

**My unit was working fine and then I got a thermal runaway (or some other error) and the LCD said "Printer Halted", but when I rebooted the printer I only get a blue screen with no output**
 * See the earlier blue screen section above. More than likely you will need to re-flash your firmware.
 
