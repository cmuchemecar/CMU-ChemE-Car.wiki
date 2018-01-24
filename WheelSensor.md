The Wheel sensor uses the same component as the [HallEffectSensor](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/HallEffectSensor) which is a US5881LUA Hall Effect Sensor.  This sensor is meant to be used as an encoder for a wheel and is more responsive than the [HallEffectSensor](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/HallEffectSensor).

<b>Note:</b> Currently, only one Wheel sensor may be used in a single program, and the pin must be either digital pin 2 or 3 on an Arduino Uno.

## Constructor
* [Data.wheelSensor](#wheelsensor)

## WheelSensor Functions
* [<i>wheelsensor</i>.readValue](#readvalue) - return the total distance the wheel has turned.
* [<i>wheelsensor</i>.passed](#passed) - determine whether the sensor has ever been passed by a magnet.
* [<i>wheelsensor</i>.ticks](#ticks) - return the number of times the sensor has been passed by a magnet.
* [<i>wheelsensor</i>.revolutions](#revolutions) - return the number of revolutions the wheel has completed.
* [<i>wheelsensor</i>.reset](#reset) - reset the sensor, set the state to not previously passed.


### wheelSensor
WheelSensor Data.wheelSensor(String <i>name</i>, byte <i>pin</i>, [Timer](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/Timer) <i>timer</i>, float <i>wheelRadius</i>, int <i>numMagnets</i>)

Returns a WheelSensor.  <i>name</i> is the name for the unique sensor and <i>pin</i> is the pin to be used as an input pin from the Arduino.  <i>timer</i> can be optionally supplied and is used for associating timestamps with the data values.  If <i>timer</i> is not supplied, a universal Timer which is used throughout the program will be used.

<i>wheelRadius</i> is the radius of the wheel in any units, and <i>numMagnets</i> is the number of magnets on the wheel.

### readValue
float <i>wheelsensor</i>.readValue()

Returns the total distance the wheel has turned based on the provided wheel radius and number of magnets.  The distance will be in whatever units the supplied wheel radius is in.  The distance returned assumes that the magnets have been evenly spaced and will have a maximum precision of (wheel circumference / number of magnets).

### passed
bool <i>wheelsensor</i>.passed()

Returns true if the sensor has ever been passed by a magnet, otherwise returns false.  The state may change at any time while the program is running.

### ticks
int <i>wheelsensor</i>.ticks()

Returns the number of times the sensor has been passed by a magnet.

### revolutions
int <i>wheelsensor</i>.revolutions()

Return the number of revolutions the wheel has completed, based on the number of magnets.

### reset
void <i>wheelsensor</i>.reset()

Resets the sensor.  Regardless of previous readings, the distances will be set back to zero, and passed will return false until the sensor is passed by a magnet.
