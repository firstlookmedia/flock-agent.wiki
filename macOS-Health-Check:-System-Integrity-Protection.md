# How To: Enable System Integrity Protection

System Integrity Protection is a macOS security feature which aims to prevent malicious apps from being able to modify protected system files and folders on your Mac. 

## To enable System Integrity Protection:

1. Click the Apple menu icon on the topmost lefthand corner of your screen (), select `Restart…`, and hold down the `Command-R` (`⌘` and `R`) keys until your Mac restarts and you see a white Apple logo. This will boot your Mac in Recovery Mode, which is necessary to enable System Integrity Protection. 

2. Once your Mac has booted into Recovery Mode, select your language of choice and click the right arrow on the bottom of the language menu.

3. When the macOS Utilities menu appears, click on the `Utilities` option on the menu bar on the top of the screen, and select `Terminal` from the dropdown menu.

4. In the Terminal window, type: `csrutil enable`. <br>
You should now receive a confirmation message in Terminal: `Successfully enabled System Integrity Protection. Please restart the machine for the changes to take effect.`

5. Click the Apple menu icon on the topmost lefthand corner of your screen (), and select `Restart`. Your Mac should now reboot in normal mode and you can proceed to login as usual.


Congratulations, you should now have System Integrity Protection successfully enabled 🎉! Protected system files and folders will now no longer be modifiable by various malware. 