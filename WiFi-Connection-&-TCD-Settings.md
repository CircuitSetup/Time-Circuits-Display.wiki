## Connecting to Your WiFi Network
1. Turn on the TCD by connecting it to usb power ([see details on power options here](https://github.com/CircuitSetup/Time-Circuits-Display/wiki/Powering-the-TCD))
1. On a mobile device, connect to the _TCD-AP_ wifi network
1. Make sure that your device stays connected to the TCD - some devices will try to automatically switch to a mobile network that has internet connectivity
1. In a browser, navigate to **192.168.4.1**
1. From here you can enter your WiFi network credentials

After the TCD connects to your WiFi network, it will be given a new IP address by your router. You can access the web interface later to change settings by going to this IP. To look up the TCD IP address, access your router, by going to 192.168.1.1, or whatever address your router is set to.

## Setting the Present Time
This can be done in 1 of 2 ways:
1. Putting in the Destination Time via keypad, then time traveling to that time by holding down 0 on the keypad
1. Connecting to your wifi network and getting time through an NTP server - this is done automatically on start up if it is connected to a network and can reach the assigned NTP server via the internet. To change the time zone and/or NTP server, see below.

## TCD Settings
The TCD has a number of settings that can be changed. Some are still being worked on in the software. They can be accessed through the web interface. They are:
1. Setting the Present Time and Last Time Departed (this can currently only be done through NTP, or by putting in the Destination Time via the keypad)
1. NTP Time Server (web interface only)
1. GMT Offset/Time Zone (web interface only)
1. Time auto rotate - this sets the duration between rotating Destination & Last Time Departed times from the movie (1-5 = 5-60min, so 1 = 5min, 2 = 10min 3 = 15min, 4 = 30min, 5 = 60min), or turning the rotation off all together (0). 
1. Brightness per display 
1. Turning the beep sound on an off ([beep sound is currently not implemented](https://github.com/CircuitSetup/Time-Circuits-Display/issues/3))
1. Play music from the SD card ([currently not implemented](https://github.com/CircuitSetup/Time-Circuits-Display/issues/4))

