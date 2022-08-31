The keypad, which is a replica of a TRW keypad, contains the control board, ESP32, lenses, enter button, volume knob, sd card slot and power supply. There are some important assembly steps that need to be followed for the keys of the number keypad to work properly with the 3d printed keypad housing and bezel.

![TCD Keypad Assembled](https://raw.githubusercontent.com/CircuitSetup/Time-Circuits-Display/master/Images/resize/tcd_keypad.jpg)

## The Number Keypad
### What You'll Need:
1. Flush cutters
2. [3d printed keypad bezel](https://github.com/CircuitSetup/Time-Circuits-Display/blob/master/Hardware/3d%20Files/keypad_bezel.stl)
3. [3d printed keypad body](https://github.com/CircuitSetup/Time-Circuits-Display/blob/master/Hardware/3d%20Files/keypad_body.stl)
4. Number keypad
5. 4 small included screws

![TCD Number Keypad Stock](https://raw.githubusercontent.com/CircuitSetup/Time-Circuits-Display/master/Images/resize/tcd_keypad_stock.jpg)

### Disassembly
The number only keypad that comes with the TCD kit needs to be disassembled. Here is how:
1. Use flush cutters to cut the plastic welds off of the back of the number keypad

![TCD Keypad Cutting Plastic Welds](https://raw.githubusercontent.com/CircuitSetup/Time-Circuits-Display/master/Images/resize/tcd_keypad_disassemble.jpg)

2. Carefully separate the keypad pcb from the white plastic housing
3. Take out the rubber key membrane and keys
4. Put the keys in the 3d printed keypad bezel minus the # and * keys (make sure they are the correct direction and order!)
5. Place the rubber key membrane over the back of the keys with the black pads up

![TCD Keypad Membrane](https://raw.githubusercontent.com/CircuitSetup/Time-Circuits-Display/master/Images/resize/tcd_keypad_numbers_back.jpg)

6. Place the modified keypad assembly in from the front of the keypad body
7. Screw in the keypad pcb with the cable connector towards the bottom

![TCD Keypad Back](https://raw.githubusercontent.com/CircuitSetup/Time-Circuits-Display/master/Images/resize/keypad_back.jpg)

## The Enter Button & Lenses
### What You'll Need:
1. 5 colored led lenses
2. [3d printed button lens bracket](https://github.com/CircuitSetup/Time-Circuits-Display/blob/master/Hardware/3d%20Files/button_lens_bracket.stl)
3. [3d printed enter button spacer](https://github.com/CircuitSetup/Time-Circuits-Display/blob/master/Hardware/3d%20Files/enter_button_spacer.stl)
4. Something to but brittle plastic

### Cut the enter button
1. The enter button needs to be cut just above the threading to fit properly in the keypad body
2. Insert the enter button spacer into the lens when cutting is complete (this pushes the enter button on the control board pcb)

### Put in the lenses
1. Take off the nuts from the led lenses
2. Insert the lenses into the lens bracket (red, yellow, green, white, white enter button) & screw on the nuts
3. Do not screw on a nut for the enter button

![TCD Keypad Lenses](https://raw.githubusercontent.com/CircuitSetup/Time-Circuits-Display/master/Images/resize/keypad_lenses.jpg)

4. Carefully snap the lens bracket into the keypad housing. It will be a tight fit and trimming of the backet and/or housing may be required.

## The Control Board
### What You'll Need:
1. Control board
2. ESP32
3. 4 included screws
4. 7p ribbon cable
5. Phillips screwdriver

### Joining Control Board & Keypad 
1. Insert the ESP32 with the usb jack towards the edge of the control board pcb
2. Connect the 7p ribbon cable from the control board to the keypad pcb
3. Carefully align the leds and enter button with the lenses already in the keypad

![TCD Keypad Control Board LEDs](https://raw.githubusercontent.com/CircuitSetup/Time-Circuits-Display/master/Images/resize/tcd_controller2.jpg)

4. Make sure the control board sits flush with the mounting tabs of the keypad
5. Use your phillips screwdriver to secure the control board to they keypad using 4 provided screws





