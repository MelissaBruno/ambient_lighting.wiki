**One thing that may be different for different computers:** Line 46 opens the port to the Arduino for serial communication. Change `Serial.list()[1]` to `Serial.list()[0]` if Arduino is the only serial device connected. Otherwise, place `println(Serial.list());` on a line nearby. When the program is ran this will display the available serial ports to try. Alternatively, check the Arduino IDE to see what port it is connected to and place in the brackets in Processing.

The code begins with two double arrays: one to keep track of the size of the monitor, followed by the array `leds` which contain the layout of the LED's as if they were on a grid. The following variables and arrays hold data for determining where on the monitor we need to look for colors, as well as information to serial data to send to the Arduino.

### Setup

The first thing we do is retrieve information about the monitor utilizing the [GraphicsEnvironment](https://docs.oracle.com/javase/7/docs/api/java/awt/GraphicsEnvironment.html) and [GraphicsDevice](https://docs.oracle.com/javase/7/docs/api/java/awt/GraphicsDevice.html) classes in Java and adjust our monitor array to match. Instead of capturing the entire screen and then analyzing that, starting at line 74, the `for` loop determines the locations of rows and columns for pixels that need to be read by finding the location of each LED.

### Draw

Here is where pixels are captured and sent to the Arduino. The important part of this is Java's [BufferedImage](https://docs.oracle.com/javase/7/docs/api/java/awt/image/BufferedImage.html) and [Robot](https://docs.oracle.com/javase/7/docs/api/java/awt/Robot.html#createScreenCapture(java.awt.Rectangle)) classes. ` image = robot[d].createScreenCapture(dispBounds[d]);` captures the pixels on the monitor of the area we want to analyze and sets it to the BaufferedImage object `image`. This information is then stores in `screenData`