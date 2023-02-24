### The following are common issues and solutions (hopefully) for them.

**Blue screen lights up but no text output when turning on the SV06.**
 * With unit unplugged check to make sure the LCD cable is firmly plugged into port EXP3
 * If the cable is fine, re-flash firmware (see re-flashing section)
 
**When homing the Y axis doesn't go all the way to the back**
 * Check the cable coming off the back of the bed. Make sure it isn't being pinched by the bed. See the SV06 upgrades section of the wiki for bed strain relief options.

**While homing the X or Y axis stops too soon and doesn't reach the hard stop at the left of the frame for the X axis or the back of the unit for the Y axis.**
 * If the Y axis is the problem make sure you look at the problem above this one, and it isn't the bed cable being pinched.
 * First try resetting the EEPROM by going to the Configuration / Advanced / Initialize EEPROM
 * If it persists go to Configuration / Advanced / TMC Drivers / Sensorless Homing and adjust the X or Y value (X if your print head doesn't go all the way to the left of the frame when homing, or Y if the bed doesn't go all the way to the back when homing). Decrease the current value by 5 and re-home. If it persists keep decreasing the value by 5.  Once you get a value that works make sure to go to Configuration / Save Settings so the changes persists
 * If you can't find a value that works try to re-flash the firmware (see reflashing section)
 
**While homing their are grinding noises as the print head hits the left of the frame or the bed hits the back of the unit.**

 * First try resetting the EEPROM by going to the Configuration / Advanced / Initialize EEPROM
 * If it persists go to Configuration / Advanced / TMC Drivers / Sensorless Homing and adjust the X or Y value (X if your print head grinds on the left of the frame when homing, or Y if the bed grinds in the back when homing). Increase the current value by 5 and re-home. If it persists keep increasing the value by 5.  Once you get a value that works make sure to go to Configuration / Save Settings so the changes persists
 * If you can't find a value that works try to re-flash the firmware (see re-flashing section)
 
 **Flashing or re-flashing firmware**
 * Download your firmware you wish to flash and place it on a 32GB or less microSD card. It must be a FAT32 formatted card. Place the .bin file of the firmware on the SD card. Make sure the card has no other .bin files or is blank. Give the bin file a new random name so it doesn't conflict with the previously flashed name. Just go with something simple like sv06.bin. Eject the card from your PC after putting the .bin file on it. With the SV06 turned off, place the SD card in the SD slot and then turn on the SV06. It will take about 10-20 seconds and then the screen should flicker and the new firmware should boot. If not check the following steps.
 * Make sure the downloaded file is on the SD card and has a .bin extension. Try renaming it to something else and keep the .bin on the end. Eject and retry.
 * If it still doesn't work try a different SD card. We have had people who have had to try 3-4 different cards to find one that worked. 
 * Make sure the SD card is formatted FAT32
 * If the only other cards you have are larger than 32GB you can still use them, but you will need to backup whatever is on them, and re-partition with a 32GB or smaller partition and format that FAT32.
 * Some people (like me) haven't had flashing issues, others have struggled with getting a good flash. It seems to be very finicky about the SD card. Stay patient and try multiple cards. 
 * Make sure your OS isn't adding some other extension to the .bin file. It has to have a .bin extension.
