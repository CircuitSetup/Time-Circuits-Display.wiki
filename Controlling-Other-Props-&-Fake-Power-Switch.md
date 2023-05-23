### Fake Power Switch (IO13)
You probably noticed that the device takes longer to boot than would be required to re-create the movie experience where Doc turns the knob and the Time Circuits immediately turn on. As a remedy, the firmware supports a fake "power switch":

If corresponding option is enabled in the Config Portal (Use fake power switch), the device will power-up, initialize everything, but stay quiet and dark. Only when the fake "power switch" is activated, the device will visually "power up". Likewise, you can also fake "power off" the device using this switch. Fake "off" disables the displays, all audio (except the alarm) and the keypad. Just like in the movie.

On Control Boards V1.3 and later, there is a dedicated header labeled "Fake PWR" to connect the switch to. The pins to be shortened by the switch are labeled "GND" and "PWR Trigger".

On earlier Control Boards (1.2 and below), the switch needs to short the pins labeled "IO13" and "GND" as shown here:

![](https://user-images.githubusercontent.com/76924199/194283241-3bee5fef-f51a-4b1a-a158-ed92292bcf32.jpg)
1. On the back of the keypad is a space for IO13 - If your control board does not have one already, solder on a 3 pin header (2.54mm spacing), or 2 wires to **IO13 and GND**. For boards with headers, you will need wire with a JST-XH connector.
1. Install a switch between **IO13 and GND** so that switching it on connects the 2 pins
1. In the settings portal ([see here for details](https://github.com/CircuitSetup/Time-Circuits-Display/wiki/8.-WiFi-Connection-&-TCD-Settings)) enable **"_Use fake power switch_"**
1. If using this feature, you'll probably want to disable the intro by un-checking **"_Play intro_"**
1. Click **Save** to save the settings
1. Provide power to the TCD via the green connector on the back of the keypad (up to 20V) or via the micro-USB port - you should see the white light on the keypad flash when first applying power
1. Turning on the switch will turn on the TCD display immediately - Turning it off will turn off the display, complete with sound effect

### External Time Travel Trigger (IO14)
This feature (ETTO) can be used to trigger an external prop to go into time travel mode, such as a Flux Capacitor or SID. The prop must have an input, or spare GPIO that can be programmed, that triggers the time travel sequence by being pulled to high at the beginning of time travel, then to low at the "Reentry phase". See the diagram below.
```
|<---------- speedo accleration ---------->|                         |<-speedo de-acceleration->|
0....10....20....................xx....87..88------------------------88...87....................0
                                           |<--Actual Time Travel -->|
                                           |  (Display disruption)   |
                                      TT starts                      Reentry phase
                                           |                         |
             |<---------ETTO lead--------->|                         |
             |                                                       |
             |                                                       |
             |                                                       |
     IO14: LOW->HIGH                                           IO14: HIGH->LOW
 ```
_ETTO lead (ETTO_LEAD_TIME) defaults to 5000ms in the firmware. This allows for the TCD sound effects to play, if enabled, and for lights to "ramp up" on the Flux Capacitor and SID_

Here is how to hook things up:
1. On the back of the keypad is a space for IO14 - If your control board does not have one already, solder on a 3 pin header (2.54mm spacing), or 2 wires to **IO14 and GND**. For boards with headers, you will need wire with a JST-XH connector.
1. Make sure that the prop that you wanting to trigger is using 3.3V logic (when a IO pin is high, it is 3.3V, NOT 5V). If not, you may need to use a small relay to control when IO14 is high.
1. Run wires for IO14 and GND to an input on your other prop.