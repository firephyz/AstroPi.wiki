### *** Currently a work in progress. Code is merely a demo of ability. ***

#  AstroPi Solar System Viewer
The AstroPi is an embedded system for viewing and exploring the solar system and observing the various objects that inhabit it such as planets, moons and human satellites. It is intended to be both an exercise in embedded system design and also a exploration in various personal hobbies of my own. As a whole, it merges together two microcontroller boards, the Raspberry Pi 3 and the Arduino Uno while also utilizing various input devices such as a turn dial, joystick and push buttons.
Once the project is completed, I would like it to operate similar to popular mobile apps and desktop virtual planetariums within which you can view the solar system as if you were looking through a telescope. The main difference however is that this would be a device dedicated entirely for that purpose. It's almost as if you have a GameBoy available for viewing the solar system. Some features I plan to add are:
* Retrieve real-time telemetry data from NASA's SPICE Toolkit. This is a collection of various language APIs and functions for gathering information on different bodies in our solar system.
* Be able to lock onto a particular target, track it as it moves in real time and zoom in to view it's size and moons. In the case that the target is a human satellite like the International Space Station, you could use this device to pinpoint where the target is above you in the sky. 
* Use velocity data and orbit approximations to project the target's orbit onto the display as well. Imagine zooming in on Jupiter for example and seeing the orbits of all of it's moons.
* Unrelated to actual functionality, I've considered manufacturing a 3D case for the final device as well.

# Overall Mechanics and Control Flow
![](https://github.com/firephyz/AstroPi/blob/master/block_diagram.PNG)

# Current Status
Presently, I've developed the main architecture of the design and I've been working on getting the various components talking to each other. Once this is complete, I'll proceed with developing the code that glues all of the components together and begins accomplishing some of my goals listed above.