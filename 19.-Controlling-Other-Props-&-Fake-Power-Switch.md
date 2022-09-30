The TCD control board, housed in the keypad, can be used to control other props and turn the display on (fake power switch) via 2 pins - IO13 & IO14. 

### Fake Power Switch (IO13)
This feature is used to turn on the TCD display immediately, such as when the TFC drive switch is turned on.
1. On the back of the keypad is a space for IO13 - Solder on a 3 pin header (2.54mm spacing), or 2 wires to **IO13 and GND**
1. Install a switch between **IO13 and GND** so that switching it on connects the 2 pins
1. In the settings portal ([see here for details](https://github.com/CircuitSetup/Time-Circuits-Display/wiki/8.-WiFi-Connection-&-TCD-Settings)) enable **"_Use fake power switch_"**
1. If using this feature, you'll probably want to disable the intro by un-checking **"_Play intro_"**
1. Click **Save** to save the settings
1. Provide power to the TCD via the green connector on the back of the keypad - you should see the white light on the keypad flash when first applying power
1. Turning on the switch will turn on the TCD display immediately - Turning it off will turn off the display, complete with sound effect

### Time Travel Trigger (IO14)