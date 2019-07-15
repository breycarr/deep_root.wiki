## Morning Stand Up

* Check-in 
Hyped. Ollie doesn’t have a migraine. Laurence feeling good. Frankie is wicked. Ben is excited after meeting and good energy after meeting. Renewed group energy

*What are we doing today?*

* Decide on stack: Python. How are we going to do it? Which libraries? Look at tutorials.  
* Clean up the code we already have - Refactor and get our badges up to scratch. 
* Update README. 
* Re-programming pins -> Get sensor onto different pins. Screen slot onto first 28 pins. How are we going to get sensor wire hidden under screen. Strip cable back and wrap it around pin.

*Blockers* 

* When will the screen arrive?
* Finding tech stack that suits all our need. We’ve only done web apps so far. Move into desktop app. 
* Which one enables live graphing?
* Do we stay in Python or expand to include JavaScript?
* Learning to re-programming the pins.

*Who's Doing What?*
*Group research into stack then after decision split into pairs by 11:30.

*Whiteboard notes*
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/12july_morning_standup.jpg)

## Regroup to Decide Teck Stack
* Tkinter for Python - Raspberry Pi inbuilt. 
* Could use API instead of database? MongoDB is a database but not relational. Most popular database for modern apps. API means won’t reload.
* JS, HHTML/CSS, Electron -> Run as Desktop app but chrome. How well does this interact with Python? What point does Electron start to work solely in JS? GgraphJS. Python commonly used for graphing - lots of good libraries. Electron can do Linux apps. Potential blocker is making backend Python to talk to front-end JS talk using Electron.  [Building a deployable Python-Electron App - Andy Bulka - Medium](https://medium.com/@abulka/electron-python-4e8c807bfa5e)
* Will be an API but not remote one. Need a database. 
* Checked with coach that our tech stack made sense --> Got the green light🚦

**Final Decision: Electron!**

## Afternoon Standup
_Check-in_
* Excited, slightly nervous about time but we should achieve MVP. Ben giving heads up about next week availability. Generally all feeling good though!

_What Did We Do During Solo Research?_
* Frankie: Created Electron app to open from command line.
* Ollie: created Electron app to call Python script, outputs in terminal 
* Laurence: Creating Electron app, playing around with CSS, trying to get chartJS to show a graph.

_What Are We Doing?_

*Hardware*
* Connect screen: Ollie + Laurence
* Reprogramming GPIO. Can we check pinout from command line as software team need to use Pi.
* Connect screen and sensor at the same time.

*Software*
* Code quality -> connect to Pi4 to test it all still works: Ben + Frankie
* Check it on mac for pytest.
* Creating ElectronJS interface: Potential mobbing
* Join JS to Python.
* If all done: update README.

_Blockers_
* Is GPIO difficult to reprogramme?
* Electron has a lot of unknown.
* Unexpected bugs in code quality.
* Getting JS and Python to work together. 

*Whiteboard notes*
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/12july_afternoon_standup.jpg?raw=true)

## Retro
_What did we do?_

* Made new MVP and extension.
* Individual research into tech stacks.
* Researched and  agreed on tech stack. Python Electron. Consulted coach.
* Hardware: Got touch screen working.
* Software: Cleaned up code. From F -> D on Code Climate and up to 9/10 out of BCH. Issue of repetition in tests. See if new definition likes a method. Could create mock folder. 
* We don’t have test coverage at the moment. 

_What went well_
* Morning meeting was good: deciding what to do next. Teamwork has been good. 
* Getting screen set up.
* Getting hype back.

_What could we improve?_
* Recognising when we’re blocked and potentially move on to something else.
* Swapping driver/navigator
* Everybody looking at Trello

_Next Steps_
* Reprogramming GPIO pins: Ollie and Frankie
* Connecting soil sensor to screen.
* Electron: Build welcome page to open on the Pi: Ben and Laurence
* Find graph display for Electron.

*Whiteboard notes*
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/12july_retro.jpg?raw=true)