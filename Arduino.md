### FastLED Library

The FastLED library was created for easy and faster programming of addressable LEDs, and it is used in this project. This library can be used on many different types of programmable LEDs and different microcontrollers.

The library can be found [here](http://fastled.io/), along with its documentation.

### Source Code

The majority of this code consists of controlling what is being sent to the LED's. We have two switched and two potentiometers. One button acts as an on/off switch, and the other turns on the ambient lighting mode.

The potentiometers are variable, so turning one counter-clockwise will turn on a white light at a low brightness. Turning up for will increase it's brightness. Alternatively, the other potentiometer does the same, however the lower values will turn on a red light, then green, then blue as you continue to turn it.