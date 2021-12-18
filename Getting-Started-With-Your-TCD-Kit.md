## The Parts
Assembly of the CircuitSetup Time Circuits Display kit is fairly straight forward. To start, lets make sure you have everything you need. 

**Your kit should have come with the following:**
* 3x Displays in (Red, Green, Yellow)
* Gels for displays (Red/Orange, Green, Yellow)
* Mounting hardware (41x screws for display enclosure to outer enclosure, display PCB to enclosures, speaker mount, keypad mount, 4x small screws for keypad PCB to bezel mount)
* Connection wiring (3x 4p JST-XH for display I2C, 1 7p JST-XH for keypad)
* ESP32 powered control board
* ESP32 dev board 
* TRW style number keypad
* Square LED lenses (2x white, 1x red/amber/green)
* RTC battery
* Small 4ohm 3W speaker
* Display time label stickers

**For orders with 3d printed parts, you should have the following:**
* Outer display enclosure – one piece (silver)
* 3x inner display enclosure (silver)
* 3x faceplates (silver)
* Keypad (Army green – smooth on top)
* Keypad lens bracket (white - snaps into keypad to hold lenses and enter button)
* Keypad inner bezel (white – smooth on top)
* Enter button spacer (white)

**If you are printing your own parts, [the stl files are located here](https://github.com/CircuitSetup/Time-Circuits-Display/tree/master/Hardware/3d%20Files)**

## What You'll Need to Assemble Your TCD Kit
* Phillips head screwdriver
* [Thin double sided tape](https://amzn.to/3yyUc5X) for display gels to display faceplates, and then to display enclosures
* [X-Acto Knife](https://amzn.to/2REnks5) or sharp scissors to cut out [faceplate sticker labels](https://github.com/CircuitSetup/Time-Circuits-Display/blob/master/Hardware/TCD_STICKERS.pdf)
* [Flush cutters like these](https://amzn.to/3yA2bzS) to take keypad apart
* 3mm or 1/8" drill bit to cut holes for the 4 AM/PM & Hour/Min LEDs in the display gels 
* Cordless drill
* [Arduino IDE](https://www.arduino.cc/en/software) or [PlatformIO](https://platformio.org/platformio-ide) to flash the ESP32 for the control board (either can be used, but the Arduino IDE may be easier if you are new to flashing MCUs)
* A power supply with at least 1000mA output. The TCD can be powered by desktop computer USB, or something like a phone charger with a Micro USB to USB cable. It can also has an on board power supply via the green connector that can accept DC power between 6-20V.

**If painting 3d printed parts:**
_There are [various methods of smoothing 3d printed parts](https://www.instructables.com/How-to-Smooth-PLA-3D-Prints/), but the following is for the old fashioned fill/sand/paint method._
* [Wet sandpaper](https://amzn.to/3ubGum9)
* [Wood filler](https://amzn.to/3viW3tB) and/or [Filler/primer](https://amzn.to/3fdRH1h)
* [Antique Pewter Hammered spray paint](https://amzn.to/2QRBZji) for the display faceplates
* [Aluminum spray paint](https://amzn.to/3hOLlqZ) for the enclosures