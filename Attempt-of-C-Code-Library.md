Once I got my Arduino code up and running, my next goal was creating a library in C that can be used for the WS2812B chip. Unfortunately, I was not able to get the code to compile through to my Arduino, however, I will explain the methods I attempted to code for down below.

**begin()** - To set up the pin being used and the # of LEDs coded for this specific project.

**fill()** - Set the hex color value for all LEDs.

**setPixelColor()** - Assign the hex color for a specific index.

**clear()** - Clear out all color assignment from the LEDs.

I am including within the project files my attempted library (**LEDStrip.h**) and typed out methods (**LEDStrip_Methods.c**).