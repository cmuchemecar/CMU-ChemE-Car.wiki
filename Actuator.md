The Actuator is the parent class for all specific actuators, meaning that each actuator can access the following functions.  It can also be used as a generic interface for writing output to an Arduino pin.

## Constructor
* [Data.actuator](#actuator)

## Actuator Functions
* [<i>actuator</i>.readValue](#readvalue) - return the actuator value based on the actuator type.
* [<i>actuator</i>.writeAnalog](#readanalog) - write a raw analog value to the pin.
* [<i>actuator</i>.writeDigital](#readdigital) - write a raw digital value to the pin.
* [<i>actuator</i>.reset](#reset) - reset the actuator.
* [<i>actuator</i>.print](#print) - print the actuator value to the serial console.
* [<i>actuator</i>.println](#println) - print the actuator value to the serial console with a trailing newline.

### actuator
Actuator Data.actuator(String <i>name</i>, byte <i>pin</i>, [Timer](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/Timer) <i>timer</i>)

Returns an Actuator.  <i>name</i> is the name for the unique actuator and <i>pin</i> is the pin to be used as an output pin from the Arduino.  <i>timer</i> can be optionally supplied and is used for associating timestamps with the data values.  If <i>timer</i> is not supplied, a universal Timer which is used throughout the program will be used.

### readValue
float <i>actuator</i>.readValue()

Returns the actuator value based on the specific actuator with specific units.  The actuator value is always the most recent value written to the actuator and has a default value of 0.0.  For the parent Actuator class, this returns a scaled value of the analog reading between 0V and 5V.  The units are in volts (V).

### writeAnalog
void <i>actuator</i>.writeAnalog(int <i>value</i>)

Writes <i>value</i> as a raw analog value based on the Arduino implementation of an analog write.

### writeDigital
void <i>actuator</i>.writeDigital(int <i>value</i>)

Writes <i>value</i> as a raw analog value based on the Arduino implementation of an digital write.

### reset
void <i>actuator</i>.reset()

Performs any steps needed to reset the actuator.  For all actuators, this is required to begin a new reading on an SD card.

### print
void <i>actuator</i>.print()

Prints the actuator value to the serial console.

### println
void <i>actuator</i>.println()

Prints the actuator value to the serial console with a trailing newline.


