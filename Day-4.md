## Morning Standup

*Check-in*
* Ben: Feeling good! Excited about getting to the MVP. Knackered.
* Laurence: Slightly tired, restless night dreaming of Raspberry Pis.
* Frankie: Well rested! Nervous about the plant soil moisture readings maxing out at 1015 overnight.
* Ollie: Woke up with the beginnings of a migraine, resolved by scooting. Annoyed by the readings maxing out but optimistic. Feeling positive about word mashups, would like to incorporate more of them into our project.

*What do we want to do today*

* Merge after code reviews (mob)
* Create the controller - TDD with mocking (mob), create our MVP
* Deciding next steps after completing our MVP

*Blockers*

* Merge conflicts
* Mocking in Python
* Soil readings/ calibration

*Whiteboard notes*
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/11july_morning_standup.jpg?raw=true)

## Afternoon Standup

*Check-in*
* Laurence: blissed out
* Ollie: migraine may be coming on
* Ben: feeling great
* Frankie: slightly dizzy from trying VR, excited to get the hardware connected

*What do we want to do this afternoon*
* Write loop the program will take in the Raspberry Pi
* Unit test Plant and Light classes, mocking the board
* Connect hardware together
* Feature test - i.e. put the sensor in air, the chilli plant, and the wet soil
* Determine next user stories/ features

*Blockers*
* Issues with hardware, plugging things in incorrectly, things going 'pop'
* Hardware merge conflicts (moving LEDs onto pi 4 pin board, conflict with soil moisture sensor)

*Whiteboard notes*
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/11july_afternoon_standup.jpg?raw=true)

## Post-MVP Meeting

*What do we want to do next*
* Re-organise project folders/ files
* Unit test Plant/ Light classes?
* Refactoring Light class
* Work on code quality
* New features/ user stories

## Next Features
* Interface? Brainstorm
* Hardware? Tubes/ pump? Lights? Display with live readings?

## Retro

*What did we do today?*
* TDD'd a controller - mocked controller dependencies (Light and Plant) successfully
* Added the app loop
* Combined the hardware onto one Raspberry Pi (LEDs and moisture sensor)
* Feature tested our MVP
* Achieved our MVP!

*What went well?*
* Seamless integration of hardware and software to make MVP
* Mobbing the TDD process - learning more about testing and mocking in Python

*Improvements*
* DRY out code, reduce method length, refactor more throughout the process
* Time block meetings - work on meeting focus

*Next Steps*
* More user stories
* Work on code quality - refactor, DRY

*Whiteboard notes*
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/11july_retro.jpg?raw=true)