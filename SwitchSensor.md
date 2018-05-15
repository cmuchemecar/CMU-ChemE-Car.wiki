The Switch sensor is an interface for any 2-state mechanical switch or electrical connection.

## Constructor
* [Data.switchSensor](#switchsensor)

## SwitchSensor Functions
* [<i>switchsensor</i>.readValue](#readvalue) - return the state of the switch, 1.0 for on and 0.0 for off.
* [<i>switchsensor</i>.on](#on) - returns whether the switch is on.
* [<i>switchsensor</i>.waitForOn](#waitforon) - wait until the switch is turned on.
* [<i>switchsensor</i>.waitForOff](#waitforoff) - wait until the switch is turned off.

### switchSensor
SwitchSensor Data.switchSensor(String <i>name</i>, byte <i>pin</i>, [Timer](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/Timer) <i>timer</i>)

Returns a SwitchSensor.  <i>name</i> is the name for the unique sensor and <i>pin</i> is the pin to be used as an input pin from the Arduino.  <i>timer</i> can be optionally supplied and is used for associating timestamps with the data values.  If <i>timer</i> is not supplied, a universal Timer which is used throughout the program will be used.  

### readValue
float <i>switchsensor</i>.readValue()

Returns the state of the switch. 1.0 indicates that the switch is on, or connected, and 0.0 indicates that the switch is off, or disconnected.

### on
bool <i>switchsensor</i>.on()

Returns true if the switch is on, and returns false if the switch is off.

### waitForOn
void <i>switchsensor</i>.waitForOn()

Stops execution of the program until the switch is turned on.

### waitForOff
void <i>switchsensor</i>.waitForOff()

Stops execution of the program until the switch is turned off.

