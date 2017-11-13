The Voltage sensor is the parent class for all specific sensors, meaning that each sensor can access the following functions.  It can also be used as a generic interface for reading input from an Arduino pin.

## Constructor
* [Data.sensor](#sensor)

## Sensor Functions
* [<i>sensor</i>.readValue](#duration) - return the sensor value based on the sensor type.
* [<i>sensor</i>.readAnalog](#readanalog) - return the raw analog value of the pin.
* [<i>sensor</i>.readDigital](#readdigital) - return the raw digital value of the pin.
* [<i>sensor</i>.reset](#reset) - reset the sensor.
* [<i>sensor</i>.print](#print) - print the sensor value to the serial console.
* [<i>sensor</i>.println](#println) - print the sensor value to the serial console with a trailing newline.

### sensor
Sensor Data.sensor(String <i>name</i>, byte <i>pin</i>, [Timer](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/Timer) <i>timer</i>)

Returns a Sensor.  <i>name</i> is the name for the unique sensor and <i>pin</i> is the pin to be used as an input pin from the Arduino.  <i>timer</i> can be optionally supplied and is used for associating timestamps with the data values.  If <i>timer</i> is not supplied, a universal Timer which is used throughout the program will be used.

### readValue
float <i>sensor</i>.readValue()

Returns the sensor value based on the specific sensor with specific units.  For the parent Sensor class, this returns a scaled value of the analog reading between 0V and 5V.  The units are in volts (V).

### readAnalog
int <i>sensor</i>.readAnalog()

Returns the raw analog value based on the Arduino implementation of an analog read.

### readDigital
int <i>sensor</i>.readDigital()

Returns the raw digital value based on the Arduino implementation of a digital read.

### reset
void <i>sensor</i>.reset()

Performs any steps needed to reset the sensor.  For all sensors, this is required to begin a new reading on an SD card.

### print
void <i>sensor</i>.print()

Prints the sensor value to the serial console.

### println
void <i>sensor</i>.println()

Prints the sensor value to the serial console with a trailing newline.


