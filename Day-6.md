## Morning Stand Up
#### Check-in
Feeling good, happy to have got the Pi hardware sorted over the weekend. Some restless nights, JavaScript dreams and mozzy bites
#### What are we doing today?
* Hit MVP for App
  * Take recordings page
    * flashes readings
    * changes colour based on soil moisture
    * graph with live plotting
    * start and stop monitoring button(s)
  * Desktop icon to start app outside the command line on RPi
* Test coverage
  * mocking for plant dependencies 
  * writing plant unit tests
* Order LED strip light for funsies
#### Blockers
* Being tired/could be on better form for brain function
* Live plotting of graph
  * Choosing library
  * Do we constantly refresh?
  * Do we use AJAX?
* Choosing eel or electron
* Quantity of things to do
* ~~Mocking~~ NOT ANYMORE!
* Balancing tasks to make sure everyone gets good learning!
#### Whiteboard notes
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/15july_morning_standup.jpg?raw=true)

## Afternoon Stand-Up
#### Check-in
Tired / slow. Chilled.

#### Tasks
* Add time to DB entries and mock time.
* *Pass in soil reading to database*
* More TDD in Pytest with databases.
* Moving in and our of the graph and zooming in and out. We don’t need this in MVP at the moment. Let’s have graph take reading every 5 seconds over a minute
* *Start/stop buttons. They need to pull in readings as they come.* Getting readings from sensor, update the screen and start sensor on a loop to put readings into a database. On start -> popular then switching ok to stop.
* Add most recent reading to chart page (“too dry” / “too wet” etc) and change background colour. 
* Need database so graph doesn’t reset everytime.
* Need to stop the graph.
* Add flash message on clicking start with page saying “Please make sure the soil sensor is in the soil before continuing” and click ok.

Without database : 
In JavaScript can get reading and change the colour of background.

#### Blockers
* JavaScript Loop with stop and start. Like .sleep.
* Integrating graph with database.
* Find way to scroll back on graph. We need to merge database. We’ll need `.all` method to get all the readings on the graph. And then add live graph. 

#### Timeboxing
At 3:30
* Ben + Frankie : start and stop button, bring up alert and change text.
* Laurence + Ollie : add time and get readings. Start button will have event listener, regroup at 3:30

#### Whiteboard notes
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/15july_afternoon_standup.jpg?raw=true)

## Retro
#### What did we do today?
* Set up databases (test & development)
  * TDD'd methods (create_entry, get_all)
* Real time graph with start stop functionality

#### What went well
* Almost at App MVP
* Adapting to new technologies (eel, plotly.js)
* Research to resolve problems and find information we need
* Feel like there's a lot less uncertainty
* Discipline with the Agile ceremonies

#### What could we improve?
* Eat/break more often/when needed
* Be careful of burnout
* Self-care

#### Next steps
* Save sensor readings to database
* Combine graph with sensor readings (database)
* Finish app MVP

#### Whiteboard notes
![](https://github.com/breycarr/deep_root/blob/master/public/images/ceremonies/15july_retro.jpg?raw=true)