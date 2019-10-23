All the code on your badge is [in the GitHub repository](https://github.com/nexmo-community/campusbadge). If you want to tinker with your new gadget, or if you need to put the original code back onto the badge (these two things may be related) then you can do that!

[Click here for fresh code to view and then upload from the Espruino IDE](https://www.espruino.com/ide/?settings={%22MODULE_AS_FUNCTION%22:true,%22SA%C2%ADVE_ON_SEND%22:1}&codeurl=https://raw.githubusercontent.com/nexmo-community/campusbadge/master/software/badge.js#) (devices bigger than a phone are recommended for this part)

**IMPORTANT! You will need to use Chrome** to connect to the badge as it is the only browser supporting Web Bluetooth.

On the badge, choose "Make Connectable" from the menu, and it will tell you its name at the bottom of the screen.

Back in your web browser, click the yellow "connect" icon in the top left and find your device by name. Finally - click the "Send to Espruino" icon in the middle bar with the up arrow on it.

You can edit the code in the editor and upload your changes!

## Troubleshooting

### Disaster Recovery

If you get to a point where you can't boot, turn off the badge, hold down BTN1 (top left), turn the power on and keep on holding down the button until it says it has unloaded the saved code.

### Web Bluetooth on Linux

On Linux, you may need to enable a setting in Chrome: <chrome://flags/#enable-experimental-web-platform-features>


