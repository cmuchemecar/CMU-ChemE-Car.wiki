The Hall Effect sensor is based on a US5881LUA Hall Effect Sensor.  It will change its reading while in contact with or near the south pole of a magnet.

## Constructor
* [Data.hallEffectSensor](#halleffectsensor)

## HallEffectSensor Functions
* [<i>halleffectsensor</i>.readValue](#readvalue) - return 1 if the magnet is on the sensor, otherwise return 0.
* [<i>halleffectsensor</i>.touched](#touched) - determine whether the sensor has ever been touched by a magnet.
* [<i>halleffectsensor</i>.on](#on) - determine whether the sensor is currently being touched by a magnet.
* [<i>halleffectsensor</i>.reset](#reset) - reset the sensor, set the state to not previously touched.


### hallEffectSensor
HallEffectSensor Data.hallEffectSensor(String <i>name</i>, byte <i>pin</i>, [Timer](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/Timer) <i>timer</i>)

Returns a HallEffectSensor.  <i>name</i> is the name for the unique sensor and <i>pin</i> is the pin to be used as an input pin from the Arduino.  <i>timer</i> can be optionally supplied and is used for associating timestamps with the data values.  If <i>timer</i> is not supplied, a universal Timer which is used throughout the program will be used.

### readValue
float <i>halleffectsensor</i>.readValue()

Returns 1 if the magnet is on the sensor, otherwise returns 0.

### touched
bool <i>halleffectsensor</i>.touched()

Returns true if the sensor has ever read a value indicating that it has been touched by a magnet, otherwise returns false.  The state will not change unless a magnet is in contact while reading the value, either using [readValue](#readvalue) or [on](#on).  Calling [touched](#touched) does not read a value.

### on
bool <i>halleffectsensor</i>.on()

Returns true if the magnet is currently on the sensor, otherwise returns false.

### reset
void <i>halleffectsensor</i>.reset()

Resets the sensor.  Regardless of previous readings, touched will now return false until reading a value indicating that it has been touched by a magnet.
