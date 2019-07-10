## Morning Stand-Up

_Check-in_ 

Frankie watched a good film - The Guilty - watch it!, Ollie a crap one, not worth naming here - both had less sleep than desired! Ollie's happy we now have Chris Plant, our plant. Rest of the team too. Ben - not much sleep but very happy and excited. Laurence - a good 8 hours again making the rest of us jealous! We have a Pi 4 now working and a bunch of hardware from Bart Biernat which has made us all excited for the day ahead.

_What do we want to do this morning_
* Connect soil sensor to Raspberry Pi 4, and get readings
* Timebox setting up 2nd Raspberry Pi 3 to 30 mins
* Test connecting LEDs and turning them on/off - to Pi 3

_Blockers_
* Can we get the 2nd raspberry pi to work + other hardware we're using?
* CircuitPython - do we need it?, bus device, code editor on Pi.
* Python mocking - monkey patch?

### Whiteboard Notes
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/10july_morning_standup.jpg?raw=true)

## Afternoon Stand-Up

_Check-in_
Ben - a good lunch (Indian! - he’s trying new restaurants each day this week). Happy that LEDs work connected to the Pi. Ollie - Disappointed not to get the first capacitive sensor working but happy overall. Frankie - top form, fully awake, also excited with LEDs working - happy with what GPIO is. Laurence happy all the hardware has eventually arrived including the capacitive moisture sensor!

_Tasks_
* Set up sensor interactivity environment on Pi 4 (timebox 1 hour)
* Connect sensor up and get data from sensor onto the Pi command line
* Create LED script

_Blockers_
* The raspberry pi environment setup
* Light class testing/mocks
* Actually getting sensor readings via the code
* Running out of time!

### Whiteboard Notes
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/10july_afternoon_standup.jpg?raw=true)

## Retro

_What did we do today?_
* Set up both Raspberry Pis
* We got hardware working! 
	* Pi 3 connected to LED lights
		* Model controls the LEDs
	* Pi 4 connected to resistive moisture sensor as a test - detected moisture, no readings though
	* Pi 4 connected to capacitive Adafruit moisture sensor
		* Code to take moisture readings on a loop (can get temp too)
		* Readings record to a file, once per minute overnight to spot any patterns

_What do we think went well_
* Getting a shed load of hardware - Thank you Bart!
* Connecting and connecting to hardware
* LEDs -> TDD LED -> extracted code from terminal
* Writing code to animate hardware
* Getting live readings from sensor, getting it to work!

_What do we think needs improving_
* More pair swapping
* Document TDD process

_Next Steps_
* One of each pair write a blogpost, particularly to help with the TDD process
* Code reviews
* Write a Plant class
* Build controller to bridge Plant and Light classes

### Whiteboard Notes
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/10july_retro.jpg?raw=true)
