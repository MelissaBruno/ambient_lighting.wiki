## Setting up the LED Pixels
* The end of the strand with the larger, more rectangular black connector is the output end. Here is where our power is connected. Take red and blue wires on the outer edges of the LED strand and connect them into the power and ground terminals, respectively, of the female jack. The 5 V power supply will then plug into the other end of the jack to power the LED's.

* At the other end of the strand, the input end, attach wires to the terminals that are connected to the blue, green, and yellow wires by inserting them directly into the connectors.

<p align="center">
<img src="https://github.com/MelissaBruno/ambient_lighting/blob/master/Media/led_conn.png?raw=true">
<br>
</p>

* Use the wires attached to the input end to connect to the Arduino:
  * The blue wire goes to a **ground pin**.
  * The green wire goes to the SPI clock, **pin 13** to allow for serial communication.
  * The yellow wire goes to SPI MOSI, **pin 11**, because the Arduino acts as the master that generates a signal to be sent to the LEDs.
  * The blue and red wires on this end are not used, but should be wrapped in electrical tape or heat shrink.

## The Control Circuit
* This is not too overly complicated. Just place two buttons and two potentiometers on the breadboard, making sure 10km pull-down resistors connect to ground for the buttons. To match the code provided, connect the buttons to digital **pin 7** and **pin 8**, then connect the potentiometers to analog **pin A0** and **pin A1**

<p align="center">
<b>Controls Breadboard</b>
<br>
<img src="https://github.com/MelissaBruno/ambient_lighting/blob/master/Media/ambient_breadboard.png?raw=true">
</p>

<p align="center">
<b>Schematic of Controls</b>
<br>
<img src="https://github.com/MelissaBruno/ambient_lighting/blob/master/Media/control_schem.png?raw=true">
</p>