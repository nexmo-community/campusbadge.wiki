Welcome to [Vonage Campus](https://www.vonage.com/campus/)! This repo is dedicated to the software for the Developer Track Conference Badges. We love all things [#badgelife](https://hackaday.com/tag/badgelife/) and we thought our attendees might enjoy this too :)

## Assemble Your Badge

The badge kit contains:

* A [Pixl.js](http://www.espruino.com/Pixl.js)
* A badge circuit board
* A battery pack
* 3 AAA batteries
* Sticky Velcro Dot
* A Lanyard

1. Put the batteries in your battery pack and check the switch is **off** before you plug it into your board (look for a little sticky out bit on the plug and a groove on the socket for it to slot into). 

    <img src="https://raw.githubusercontent.com/nexmo-community/campusbadge/master/images/board-with-battery.jpg" />

    There is an optional screw for your battery box to keep it shut, it should hold on with just the clip alone but if you want to be sure we have some small screwdrivers you can borrow.

2. The Pixl.js fits onto the board. The board has five lights along the top of it, and the Pixl.js has a micro-USB socket on its right hand side so hopefully this helps to line up the pieces! Line up the pins and holes on the _left_ hand side (there are variable numbers of pins and holes, that's expected).

    <video><source src="https://raw.githubusercontent.com/nexmo-community/campusbadge/master/images/battery-assembly.mp4"></video>

3. You can attach the battery pack to the back of the badge using the velcro dots, you might want to loop the wire through behind the Pixl first, Make sure to put the velcro on the opposite side to the power switch.

4. The lanyard attaches into the holes in the top of your badge circuit board, we don't recommend attaching to the Pixl directly.

5. Now turn it on, you will get to a screen that says "Your Name Here".

### Buttons

If you look at the sides of the screen you will find four (small) buttons. These are:

* **BTN1** in the top left
* **BTN2** in the top right
* **BTN3** in the bottom right
* **BTN4** in the bottom left

The left hand side controls the menu (BTN1 and BTN4 to go up and down respectively), and BTN3 in the bottom right selects.

## Configuring Your Name

You can set your own name! Actually "First Name" is more like "top line of text" and "Second Name" is really "second line of text" so do whatever you like with these fields.

1. Enable the Bluetooth on your badge by selecting "Make Connectable" from the menu.

2. Go to <https://static.nexmodev.com/badge.html> on your phone and enter your details.

3. Click "Send to Badge".

4. Count to ten.

5. Turn your badge off and on again.

Well done! You and your badge are friends now :)

## Badge Features

We've put together some fun features for you to enjoy in between letting your badge display your name today. Find out more:

* [Backlight](Backlight)
* [Lights](Lights)
* [Sound](Sound)
* [DTMF Dialer](DTMF-Dialer)
* [WiFi](WiFi) _(optional)_
* [T-Rex](T-Rex)
* [Flappy Bird](FlappyBird)


You can also edit and refresh the [[Code]] at any time - the [GitHub repoo](https://github.com/nexmo-community/campusbadge) is public and patches are welcome.
