**One thing that may be different for different computers:** Line 46 opens the port to the Arduino for serial communication. Change `Serial.list()[1]` to `Serial.list()[0]` if Arduino is the only serial device connected. Otherwise, place `println(Serial.list());` on a line nearby. When the program is ran this will display the available serial ports to try. Alternatively, check the Arduino IDE to see what port it is connected to and place in the brackets in Processing.

The code begins with two double arrays: one to keep track of the size of the monitor, followed by the array `leds` which contain the layout of the LED's as if they were on a grid. The following variables and arrays hold data for determining where on the monitor we need to look for colors, as well as information to serial data to send to the Arduino.

### Setup

Lines 55-56 utilize Java's [GraphicsEnvironment](https://docs.oracle.com/javase/7/docs/api/java/awt/GraphicsEnvironment.html) and [GraphicsDevice](https://docs.oracle.com/javase/7/docs/api/java/awt/GraphicsDevice.html) libraries to retrieve the connected monitor.

Initially, I expected to take screen caps of the monitor first, then define the outer edges of each capture, average the RGB values of pixels in that area, and send that information to the Arduino. Instead, I found out I can utilize Java's [Robot](https://docs.oracle.com/javase/7/docs/api/java/awt/Robot.html) class to layout a grid over the monitor (line 58).

At the beginning, we defined how many LED's were on each side as well as their specific location in a rectangular grid. So now that there is a grid placed over the monitor, line 75 begins where the width and height of this grid is divided to match the LED's. In my code, there are 6 LED's on the sides and 9 on the top and bottom, so the grid is divided into 6 rows and 9 columns. Then it specifies a column along each side and a row along the top and bottom. Basically, we are defining the the boundaries of pixels that we want to average for each LED.

### Draw

Here is where pixels are captured:
```
BufferedImage image;
image = robot[0].createScreenCapture(bounds[0]);
screenData[0] = ((DataBufferInt)image.getRaster().getDataBuffer()).getData();
```
`robot[0].createScreenCapture(bounds[0]);` captures a rectangle and creates a [BufferedImage](https://docs.oracle.com/javase/7/docs/api/java/awt/image/BufferedImage.html) object. This image is made of a _raster_, or a rectangular array of pixels. We can get the data from that raster and store it as `screenData`:

```
screenData[0] = ((DataBufferInt)image.getRaster().getDataBuffer()).getData();
```

Starting at line 145, we pull pixels from that raster and create a single pixel by averaging out their RGB values.

### Serial Communication and Analyzing the Display Block

For these two particular parts I adapted code from AdaFruit's [Adalight](https://github.com/adafruit/Adalight), which helped me to understand the serial communication side of this project (and analyzing the display block proved to be difficult). However, the serial communcation is somewhat adjusted.

**Serial Communication**

```
  serialData[0] = 'M';
  serialData[1] = 'e';
  serialData[2] = 'l';
  serialData[3] = (byte)((leds.length - 1) >> 8);
  serialData[4] = (byte)((leds.length - 1) & 0xff);
  serialData[5] = (byte)(serialData[3] ^ serialData[4] ^ 0x55);
```

Before opening the port, the first three bytes being sent is a header, a.k.a "magic word". In the initial code, when the port is open, Processing reads from each serial device until it finds the matching header. This helped with syncing, and there was initially a timeout in the case that there were multiple serial devices connected and it could not find the Arduino within a certain amount of time. However, by this point we have already determined the port and have no need to search for it. Instead, set `ports[1]` at line 125 to match the port at line 46.