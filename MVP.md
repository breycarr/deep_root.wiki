# Minimal Viable Product

A red light, attached to a Raspberry Pi, will turn on if the plant soil moisture is too low for that particular plant. A green light will turn on if the plant is happy and a blue light will turn on if the soil has too much moisture.

```
As a user, 
So I can see if my plant’s soil moisture level is within the optimal range,
I want to know the current moisture levels. 

As a user, 
So I can know when to water my plant, 
I want to see a red light if my plant’s soil moisture is too low.

As a user, 
So I can easily tell if my plant is happy, 
I want to see a green light if my plant’s soil moisture is within range.

As a user, 
So I can easily tell if I need to drain the water in my plant,
I want to see a blue light if my plant’s soil moisture is too high.
```

### Basic Setup
A moisture sensor in the soil --> raspberry pi  connected to cables with lights which are placed in the breadboard. 

#### Hardware
- Raspberry Pi
- Moisture sensor
- LEDs
- Breadboard

#### Software
- Python
- Testing: PiTest

#### Model
![](https://github.com/breycarr/deep_root/blob/master/public/images/models/deep_root_mvp_model.png)

#### Whiteboard Notes
![](https://github.com/breycarr/deep_root/blob/master/public/images/models/MVP_and_user_stories.jpg?raw=true)