As it currently stands, all of the code that I've used for the demo was written entirely by me.
### Arduino Uno Code
The Arduino control code is written as a simple input gathering loop and it reports an input event if one is present 30 times a second. The rotary turn dial code was particularly difficult to get working correctly because of the tight timing restraints that it demanded; polling proved to be insufficient when the dial was turned at any moderate speed.

In addition to the input gathering code, I also have a portion of code that is responsible for communicating with the Raspberry Pi. As of now, this is as simple as sending 4 bits serially on the one data line during every rising edge of the Raspberry Pi's Arduino control clock wire.

### Raspberry Pi Display Code
Rendering to the display was a particularly fun bit of code to get working correctly. Given that Linux exposes every device as a simple file, I had to essentially write a file IO wrapper that wrote data directly to /dev/fb1, the LCD framebuffer. 