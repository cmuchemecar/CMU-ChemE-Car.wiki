The Photo sensor is based on a photoresistor and a voltage divider in which the measured resistance changes based on the amount of light on the sensor.

## Constructor
* [Data.photoSensor](#photosensor)

## PhotoSensor Functions
* [<i>photosensor</i>.readValue](#readvalue) - return the sensor resistance in Ohms (Ω).

### photoSensor
PhotoSensor Data.photoSensor(String <i>name</i>, byte <i>pin</i>, [Timer](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/Timer) <i>timer</i>, float <i>R</i>)

Returns a PhotoSensor.  <i>name</i> is the name for the unique sensor and <i>pin</i> is the pin to be used as an input pin from the Arduino.  <i>timer</i> can be optionally supplied and is used for associating timestamps with the data values.  If <i>timer</i> is not supplied, a universal Timer which is used throughout the program will be used.  

<i>R</i> is the total resistance value in Ohms (Ω) placed in series with the sensor.

### readValue
float <i>photosensor</i>.readValue()

Returns the sensor resistance in Ohms (Ω).

