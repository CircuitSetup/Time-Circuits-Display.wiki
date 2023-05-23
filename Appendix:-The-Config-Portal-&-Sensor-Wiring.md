## Appendix A: The Config Portal

### Main page

#### &#9654; Configure WiFi
Clicking this leads to the WiFi configuration page. On that page, you can connect your clock to your WiFi network by selecting/entering the SSID (WiFi network name) as well as a password (WPA2). By default, the clock's IP address is requested via DHCP. However, you can also configure a static IP for the clock by entering the IP, netmask, gateway and DNS server. All four fields must be filled for a valid static IP configuration. If you want to stick to DHCP, leave those four fields empty.

#### &#9654; Setup
This leads to the [Setup page](#setup).

#### &#9654; Restart
This reboots the clock. No confirmation dialog is displayed.

#### &#9654; Update
This leads to the firmware update page. You can select a locally stored firmware image file to upload (such as the ones published here in the install/ folder).

#### &#9654; Erase WiFi Config
Clicking this (and saying "yes" in the confirmation dialog) erases the WiFi configuration (WiFi network and password) and reboots the device; it will restart in "access point" mode. See [here](https://github.com/CircuitSetup/Time-Circuits-Display#short-summary-of-first-steps).

---

### Setup

#### Basic settings

#### &#9654; Make time travels persistent
See [here](https://github.com/CircuitSetup/Time-Circuits-Display#persistent--non-persistent-time-travels)

#### &#9654; Alarm base is real present time
Selects whether the alarm and sound-on-the-hour are based on real, actual present time, or "present" time as displayed (eg after a time travel).

Note that the night mode schedules and the Reminder are always based on actual present time.

#### &#9654; Play intro
Selects whether the animated "Back to the Future" intro should be played upon power-up.

#### &#9654; 24-hour clock mode
Selects 24-hour clock mode, ie hours go from 0 to 23, "AM" and "PM" are permanently dark.

#### &#9654; Default beep mode
Selects the power-up ["beep"](https://github.com/CircuitSetup/Time-Circuits-Display#beep-on-the-second) mode. "Auto: xx secs" enables the beep for xx seconds after entering a destination time, after triggering a time travel, and upon (real or fake) power-on. Can be changed at any time by typing 000 (off), 001 (on), 002 (Auto 30secs) or 003 (Auto 60secs) followed by ENTER.

#### &#9654; Time-cycling interval
In "decorative" mode the device cycles through a list of pre-programmed, movie-accurate *destination* and *last time departed* times. This mode is enabled by setting the "Time-cycling Interval" to anything but "off". The device will cycle through named list every 5th, 10th, 15th, 30th or 60th minute, and thereby change the displays. Set the interval to "off" to disable "decorative" mode. See [here](https://github.com/CircuitSetup/Time-Circuits-Display#time-cycling)

### Network & time synchronization settings

#### &#9654; Hostname
The device's hostname in the WiFi network. Defaults to 'timecircuits'. This also is the domain name at which the Config Portal is accessible from a browser in the same local network. The URL of the Config Portal then is http://<i>hostname</i>.local (the default is http://timecircuits.local)

If you have more than one clock in your local network, please give them unique hostnames.

#### &#9654; WiFi connection attempts
Number of times the firmware tries to reconnect to a WiFi network, before falling back to AP-mode. See [here](https://github.com/CircuitSetup/Time-Circuits-Display#short-summary-of-first-steps)

#### &#9654; WiFi connection timeout
Number of seconds before a timeout occurs when connecting to a WiFi network. When a timeout happens, another attempt is made (see immediately above), and if all attempts fail, the device falls back to AP-mode. See [here](https://github.com/CircuitSetup/Time-Circuits-Display#short-summary-of-first-steps)

#### &#9654; Periodic reconnection attempts
Selects whether periodic re-connection attempts (between 12am and 6am) should be made after a failure to connect to a configured WiFi network.

In typical home setups with 24/7 WiFi, this option hardly matters. However, if you have connected your clock to your WiFi network, but move it between environments (eg home and car) on a regular basis, uncheck this to keep the clock from searching for your configured WiFi network unnecessarily. 

#### &#9654; WiFi power save timer
See [here](https://github.com/CircuitSetup/Time-Circuits-Display#wifi-power-saving-features)

#### &#9654; WiFi power save timer (AP-mode)
See [here](https://github.com/CircuitSetup/Time-Circuits-Display#wifi-power-saving-features)

#### &#9654; Time zone
The time zone of the place where the device is operated. Has to be in POSIX format. Needs to be set in order to use NTP or GPS, and for DST (daylight saving). Defaults to UTC0. See [here](https://github.com/nayarsystems/posix_tz_db/blob/master/zones.csv) or [here](https://github.com/realA10001986/Time-Circuits-Display/blob/main/timeszones.csv) for a list of valid time zones.

#### &#9654; NTP Server
Name of your preferred NTP (network time protocol) server for time synchronization. Leave this empty to disable NTP.

### World Clock mode

#### &#9654; Time zone for Destination Time display
The time zone for the red display in [World Clock mode](https://github.com/CircuitSetup/Time-Circuits-Display#world-clock-mode). Default: unset. Needs to be in [Posix](https://github.com/nayarsystems/posix_tz_db/blob/master/zones.csv) format.

#### &#9654; Time zone for Last Time Dep. display
The time zone for the yellow display in [World Clock mode](https://github.com/CircuitSetup/Time-Circuits-Display#world-clock-mode). Default: unset. Needs to be in [Posix](https://github.com/nayarsystems/posix_tz_db/blob/master/zones.csv) format.

#### &#9654; City/location name
For each World Clock time zones, a city or location name can be configured. For example "SYDNEY" or "LORD HOWE". This name will be shown every few seconds alternately with time.

#### &#9654; Use GPS as time source
If a [GPS receiver](https://github.com/CircuitSetup/Time-Circuits-Display#gps-receiver) is connected, this selects whether GPS time is used for time synchronization.

### Night-mode
#### &#9654; Destination time off in night mode

Selects whether the *destination time* display is dimmed or switched of in night mode.

#### &#9654; Present time off in night mode
Selects whether the *present time* display is dimmed or switched of in night mode.

#### &#9654; Last time dep. off in night mode
Selects whether the *last time departed* display is dimmed or switched of in night mode.

#### &#9654; Scheduled night-mode
Enables or disables schedules night mode, as configured by the following options. See [here](https://github.com/CircuitSetup/Time-Circuits-Display#night-mode)

#### &#9654; Schedule
Selects a schedule for night-mode. See [here](https://github.com/CircuitSetup/Time-Circuits-Display#night-mode)

#### &#9654; Daily night-mode start hour
If "Daily" is chosen in the "Schedule"-drop-down, enter night-mode start hour here.

#### &#9654; Daily night-mode end hour
If "Daily" is chosen in the "Schedule"-drop-down, enter night-mode end hour here.

#### &#9654; Use light sensor
Select whether to use a light sensor's data to enable night-mode. See [here](https://github.com/CircuitSetup/Time-Circuits-Display#night-mode).

#### &#9654; Light (lux) threshold
If the light sensor reports a number of lux below or equal to this value, night-mode is activated. See [here](https://github.com/CircuitSetup/Time-Circuits-Display#night-mode).

### Temperature/humidity sensor settings

#### &#9654; Use temperature sensor
Select whether to use a temperature/humidity sensor. The sensor data is used for room condition mode, and the temperature is optionally displayed on a connected Speedo display. See [here](https://github.com/CircuitSetup/Time-Circuits-Display#room-condition-mode-temperaturehumidity-sensor)

#### &#9654; Display in °Celsius
Selects between Fahrenheit and Celsius for temperature display.

#### &#9654; Temperature offset
This offset, which can range from -3.0 to 3.0, is added to the sensor measurement, in order to compensate sensor inaccuracy or suboptimal sensor placement.

### Speedometer settings

#### &#9654; Use speedometer display
Check this if you have an external speedo display connected and want to use it. See [here](https://github.com/CircuitSetup/Time-Circuits-Display#speedometer)

#### &#9654; Display type
Type of speedo display. Several types are supported, mostly Adafruit or Seeed/Grove LED segment displays. For 4-digit-displays there are options to display speed left- or right-aligned. Two special options for Adafruit 828 and 1911 are at the end of the list; use these if you connect only one 2-digit-tube to the respective i2c backpack.

See [here](https://github.com/CircuitSetup/Time-Circuits-Display#speedometer).

#### &#9654; Speedo brightness
Brightness of speedo display when displaying speed.

#### &#9654; Speedo sequence speed factor
Since the DMC-12 wasn't the world's fastest car, it's acceleration figures might soon cause boredom if played in real-time as part of the time travel sequence with a speedo display. This factor speeds up the acceleration. 2.0 means twice as fast as the real car.

#### &#9654; Display GPS speed
If a GPS receiver is connected, this selects whether to display GPS speed on the speedo display. This only makes sense if the Time Circuits are mounted in a car. See [here](https://github.com/CircuitSetup/Time-Circuits-Display#gps-receiver)

#### &#9654; Display temperature
Selects whether temperature as received from a suitable sensor is displayed on the speedo display, when it is idle (ie no time travel is in progress).

#### &#9654; Temperature brightness
Brightness of speedo display when displaying temperature.

#### &#9654; Temperature off in night mode
Selects whether the temperature display is dimmed or switched of in night mode.

### External switches/buttons

#### &#9654; Use fake power switch
Check this if you want to use a fake power switch. See [here](https://github.com/CircuitSetup/Time-Circuits-Display/wiki/Controlling-Other-Props-&-Fake-Power-Switch#fake-power-switch-io13)

#### &#9654; External time travel button: Delay
Selects a delay (in milliseconds) from when pressing the external time travel button until the time travel sequence starts. See [here](https://github.com/CircuitSetup/Time-Circuits-Display/wiki/Controlling-Other-Props-&-Fake-Power-Switch#external-time-travel-trigger-io14)

#### &#9654; Play complete time travel sequence
For externally triggered time travels, this selects if the entire sequence (including acceleration, if a speedo is available) should be played, or the only the short re-entry sequence. See [here](https://github.com/CircuitSetup/Time-Circuits-Display/wiki/Controlling-Other-Props-&-Fake-Power-Switch#external-time-travel-trigger-io14)

### Settings for other peripherals

#### &#9654; Use compatible external props
This selects whether a GPIO pin is activated upon a time-travel in order to control external props. See [here](https://github.com/CircuitSetup/Time-Circuits-Display)

#### &#9654; Play time travel sounds
If other props are connected, they might bring their own time travel sound effects. In this case, you can uncheck this to disable the Time Circuit's own time travel sounds. Note that this only covers sounds played during time travel, not other sound effects.

### Home Assistant / MQTT settings

#### &#9654; Use Home Assistant (MQTT 3.1.1)
If checked, the TCD will connect to the broker (if configured) and send and receive messages via [MQTT](https://github.com/CircuitSetup/Time-Circuits-Display#home-assistant--mqtt)

#### &#9654; Broker IP[:port] or domain[:port]
The broker server address. Can be a domain (eg. "myhome.me") or an IP address (eg "192.168.1.5"). The default port is 1883. If different port is to be used, it can be specified after the domain/IP and a colon ":", for example: "192.168.1.5:1884". Specifying the IP address is preferred over a domain since the DNS call adds to the network overhead. Note that ".local" (MDNS) domains are not supported.

#### &#9654; User[:Password]
The username (and optionally the password) to be used when connecting to the broker. Can be left empty if the broker accepts anonymous logins.

#### &#9654; Topic to subscribe to
A topic the TCD subscribes to in order to display messages on the *Destination Time" display.

### Music Player settings

#### &#9654; Shuffle at startup
When checked, songs are shuffled when the device is booted. When unchecked, songs will be played in order.

### Other settings

#### &#9654; Save alarm/volume settings on SD
If this is checked, alarm and volume settings are stored on the SD card. This helps to minimize write operations to the internal flash memory and to prolong the lifetime of your clock. See [Flash Wear](https://github.com/CircuitSetup/Time-Circuits-Display#flash-wear).

#### &#9654; 4MHz SD clock speed
By default, the clock speed for SD card access is set to 16MHz. If you experience problems with your SD card, such as sound cut-offs or the card being inaccessible, try setting the clock speed to 4MHz by checking this option. (General note: Not all SD cards work with the device. If the SD card is inaccessible with both clock speed settings, try another SD card brand. For instance, I had no luck with a Sandisk Ultra 32GB.)

## Appendix B: Sensor wiring

The light and temperature sensors, the speedo display as well as the GPS receiver are to be wired as follows:

On the TCD control board, there are currently three i2c bus breakouts, one of which has a JST-XH header soldered on; it does not matter which one you use to connect your sensors/GPS. To avoid soldering wires directly to the board, I recommend to solder on [JST-XH](https://www.amazon.com/s?k=jst+xh) 4-pin headers to the other two i2c breakouts as well (like in the second picture).

![i2c](https://user-images.githubusercontent.com/76924199/212406576-fbd71836-1862-4632-a3ac-decbfa6b7eb2.jpg)

![i2c](https://user-images.githubusercontent.com/76924199/212406002-c6887b39-8bac-49b1-8318-35838fba44d0.jpg)

Important: The TCD control board delivers and drives the i2c bus on 5V. Most sensors/GPS receivers operate on 3.3V. Therefore, you cannot connect the sensor chips directly to the TCD control board without a level-shifter. This goes for the power supply as well as the i2c bus signals (SDA, SCL).

On most sensor boards the pins are named as follows, and need to be connected to the corresponding pins on the control board:

<table>
    <tr>
     <td align="center">Sensor PCB</td><td align="center">TCD control board</td>
    </tr>
    <tr>
     <td align="center">VIN or 5V</a></td>
     <td align="center">5V</td>
    </tr>
    <tr>
     <td align="center">GND</td>
     <td align="center">GND</td>
    </tr>
    <tr>
     <td align="center">SDA<br>(SDI on BME280)</td>
     <td align="center">SDA</td>
    </tr>
    <tr>
     <td align="center">SCL<br>(SCK on BME280)</td>
     <td align="center">SCL</td>
    </tr>
</table>

Do not connect anything to "3V0".

### i2c addresses

Most sensors either only support one i2c address, or are recognized by the firmware (only) by their default address. For those, nothing must be done in order to use them with the Time Circuits Display.

For the TMP117 and HTU31D sensors, their address needs to changed in order to be recognized by the firmware. On the Adafruit breakouts, this is done by connecting two solder pads on the back side of the PCB:

<img src="https://user-images.githubusercontent.com/76924199/211666279-c578566f-e517-4d70-b50c-929b12c57c86.png">

This image shows the HTU31D PCB's back side. Connect (shorten) those two pads in order to change the address. It looks similar on the TMP117.

### Multiple i2c devices

If going by the book, multiple i2c devices should be daisy chained; however, I had sensors, speedo and GPS receivers run in parallel without issues for months.

Note that you can only use one per device type (temperature/humidity sensor, light sensor, GPS receiver, Speedo display) at a time.