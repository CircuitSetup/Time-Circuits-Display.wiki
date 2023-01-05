## Appendix: The Config Portal

### Basic settings
#### Make time travels persistent
On the Config Portal's "Setup" page, there is an option item named "Make time travels persistent". The default is yes.

If time travels are persistent
- a user-programmed *destination time* is always stored in flash memory, and retrieved from there after a power-loss. It can be programmed through the keypad menu, or ahead of a time travel by typing mmddyyyyhhMM/mmddyyyy/hhMM plus ENTER. In both cases, the time is stored in flash memory and retrieved upon power-on.
- *last time departed* as displayed at any given point is always stored in flash memory, and retrieved upon power-on.
- *present time*, be it actual present time or "fake" after time travelling, will continue to run while the device is not powered, as long as its battery lasts, and displayed on power-up.

If time travels are non-persistent
- a user-programmed *destination time* is only stored to flash memory when programmed through the keypad menu, but not if entered ahead of a time travel (ie outside of the keypad menu, just by typing mmddyyyyhhMM/mmddyyyy/hhMM plus ENTER).
- a user-programmed *last time departed* is only stored to flash memory when programmed through the keypad menu, but not if the result of a time travel.
- *present time* is always reset to actual present time upon power-up.

If you want your device to display exactly the same after a power loss, choose persistent (and set the Time-rotation Interval to 0). 

If you want to display your favorite *destination time* and *last time departed* upon power-up, and not have time travels overwrite them in flash memory, choose "non-persistent", and program your times through the keypad menu (and set the Time-rotation Interval to 0). Those times will never be overwritten in flash memory by later time travels. Note, however, that the times displayed might actually change due to time travels.

Note that a non-zero Time-rotation Interval will force the device to cycle through the list of pre-programmed times, regardless of your time travel persistence setting. This cycling will, however, be paused for 30 minutes after you entered a new destination time and/or travelled in time.

#### Alarm base is real present time
Selects whether the alarm, sound-on-the-hour and night-mode schedules are based on real, actual present time, or "present" time as displayed (eg after a time travel).

#### Play intro
Selects whether the animated "Back to the Future" intro should be played upon power-up.

#### 24-hour clock mode
Selects 24-hour clock mode, ie hours go from 0 to 23, "AM" and "PM" are permanently dark.

#### Time-rotation interval
In "decorative" mode the device cycles through a list of pre-programmed, movie-accurate *destination* and *last time departed* times. This mode is enabled by setting the "Time-rotation Interval" to anything but "off". The device will cycle through named list every 5th, 10th, 15th, 30th or 60th minute, and thereby change the displays. Set the interval to "off" to disable "decorative" mode. See [here](#operation-basics)

### Network & time synchronization settings

#### Hostname
The device's hostname in the WiFi network. Defaults to 'timecircuits'. This also is the domain name at which the Config Portal is accessible from a browser in the same local network. The URL of the Config Portal then is http://<i>hostname</i>.local (the default is http://timecircuits.local)

If you have more than one clock in your local network, please give them unique hostnames.

#### WiFi connection attempts
Number of times the firmware tries to reconnect to a WiFi network, before falling back to AP-mode. See [here](#short-summary-of-first-steps)

#### WiFi connection timeout
Number of seconds before a timeout occurs when connecting to a WiFi network. When a timeout happens, another attempt is made (see immediately above), and if all attempts fail, the device falls back to AP-mode. See [here](#short-summary-of-first-steps)

#### WiFi power save timer
The Config Portal offers two options for WiFi power saving, one for AP-mode (ie when the device acts as an access point), one for station mode (ie when the device is connected to a WiFi network). Both options do the same: They configure a timer after whose expiry WiFi is switched off; the device is no longer transmitting or receiving data over WiFi. 

The timers can be set to 0 (which disables them; WiFi is never switched off; this is the default), or 10-99 minutes. 

The reason for having two different timers for AP-mode and for station mode is that if the device is used in a car, it might act as an access point, while at home it is most probably connected to a WiFi network as a client. Since in a car, WiFi will most likely not be used on a regular basis, the timer for AP mode can be short (eg 10 minutes), while the timer for station mode can be disabled.

After WiFi has been switched off due to timer expiry, it can be re-enabled by holding "7" on the keypad for approx. 2 seconds, in which case the timers are restarted (ie WiFi is again switched off after timer expiry).

#### WiFi power save timer (AP-mode)
See above

#### Timezone
The time zone of the place where the device is operated. Has to be in POSIX format. Needs to be set in order to use NTP or GPS, and for DST (daylight saving). Defaults to UTC0.

#### NTP Server
Name of your preferred NTP (network time protocol) server for time synchronization. Leave this empty to disable NTP.

#### Use GPS as time source
If a GPS receiver is connected, this selects whether GPS time is used for time synchronization.

### Display preferences
#### Destination Time display brightness
Selects the brightness of the *destination time* display. Ranges from 0 (darkest) to 15 (brightest).

#### Present Time display brightness (0-15)
Selects the brightness of the *present time* display. Ranges from 0 (darkest) to 15 (brightest).

#### Last Time Dep. display brightness
Selects the brightness of the *last time departed* display. Ranges from 0 (darkest) to 15 (brightest).

### Night-mode
#### Destination time off in night mode
Selects whether the *destination time* display is dimmed or switched of in night mode.

#### Present time off in night mode
Selects whether the *present time* display is dimmed or switched of in night mode.

#### Last time dep. off in night mode
Selects whether the *last time departed* display is dimmed or switched of in night mode.

#### Scheduled night-mode
Enables or disables schedules night mode, as configured by the following options. 

#### Schedule
Selects a schedule for night-mode. 

#### Daily night-mode start hour (0-23)
If "Daily" is chosen in the "Schedule"-drop-down, enter night-mode start hour here.

#### Daily night-mode end hour (0-23)
If "Daily" is chosen in the "Schedule"-drop-down, enter night-mode end hour here.

#### Use light sensor
Select whether to use a light sensor's data to enable night-mode. 

#### Light (lux) threshold
If the light sensor reports a number of lux below or equal to this value, night-mode is activated. 

### Temperature/humidity sensor settings
#### Use temperature sensor
Select whether to use a temperature/humidity sensor. The sensor data is used for room condition mode, and the temperature is optionally displayed on a connected Speedo display. 

#### Display in °Celsius
Selects between Fahrenheit and Celsius for temperature display.

#### Temperature offset
This offset, which can range from -3.0 to 3.0, is added to the sensor measurement, in order to compensate sensor inaccuracy or suboptimal sensor placement.

### Speedometer settings
#### Use speedometer display
Check this if you have an external speedo display connected and want to use it.

#### Display type
Type of speedo display. Several types are supported, mostly Adafruit or Seeed/Grove LED segment displays.

#### Speedo brightness
Brightness of speedo display when displaying speed.

#### Speedo sequence speed factor
Since the DMC-12 wasn't the world's fastest car, it's acceleration figures might soon cause boredom if played in real-time as part of the time travel sequence with a speedo display. This factor speeds up the acceleration. 2.0 means twice as fast as the real car.

#### Display GPS speed
If a GPS receiver is connected, this selects whether to display GPS speed on the speedo display. This only makes sense if the Time Circuits are mounted in a car.

#### Display temperature
Selects whether temperature as received from a suitable sensor is displayed on the speedo display, when it is idle (ie no time travel is in progress).

#### Temperature brightness
Brightness of speedo display when displaying temperature.

### External switches/buttons
#### Use fake power switch
Check this if you want to use a fake power switch. See [here](https://github.com/CircuitSetup/Time-Circuits-Display/wiki/Controlling-Other-Props-&-Fake-Power-Switch#fake-power-switch-io13)

#### External time travel button: Delay
Selects a delay (in milliseconds) from when pressing the external time travel button until the time travel sequence starts. See [here](https://github.com/CircuitSetup/Time-Circuits-Display/wiki/Controlling-Other-Props-&-Fake-Power-Switch#external-time-travel-trigger-io14)

#### Play complete time travel sequence
For externally triggered time travels, this selects if the entire sequence (including acceleration, if a speedo is available) should be played, or the only the short re-entry sequence. See [here](https://github.com/CircuitSetup/Time-Circuits-Display/wiki/Controlling-Other-Props-&-Fake-Power-Switch)

### Settings for other peripherals
#### Use compatible external props
This selects whether a GPIO pin is activated upon a time-travel in order to control external props. See [here](https://github.com/CircuitSetup/Time-Circuits-Display/wiki/Controlling-Other-Props-&-Fake-Power-Switch)

#### Play time travel sounds
If other props are connected, they might bring their own time travel sound effects. In this case, you can uncheck this to disable the Time Circuit's own time travel sounds. Note that this only covers sounds played during time travel, not for other sound effects.

### Music Player settings
#### Music folder number
Selects the folder number for the Music Player. The folders are named "music0" through "music9"; this config option selects the digit in the folder name.

#### Shuffle at startup
When checked, songs are shuffled when the device is booted. When unchecked, songs will be played in order.

### Other settings
#### 4MHz SD clock speed
By default, the clock speed for SD card access is set to 16MHz. If you experience problems with your SD card, such as sound cut-offs or the card being inaccessible, try setting the clock speed to 4MHz by checking this option. (General note: Not all SD cards work with the device. If the SD card is inaccessible with both clock speed settings, try another SD card brand. For instance, a Sandisk Ultra 32GB will not work.)