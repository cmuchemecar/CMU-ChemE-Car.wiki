The Temperature sensor is based on a TMP36 Temperature Sensor.  It has a range of -40C to 150C, or -40F to 302F.

## Constructor
* [Data.temperatureSensor](#temperaturesensor)

## TemperatureSensor Functions
* [<i>temperaturesensor</i>.readValue](#readvalue) - return the input temperature in Celsius (C) or Fahrenheit (F).
* [<i>temperaturesensor</i>.setMode](#setmode) - switch the reading mode between Celsius (C) and Fahrenheit (F).


### temperatureSensor
TemperatureSensor Data.temperatureSensor(String <i>name</i>, byte <i>pin</i>, [Timer](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/Timer) <i>timer</i>, int <i>mode</i>)

Returns a TemperatureSensor.  <i>name</i> is the name for the unique sensor and <i>pin</i> is the pin to be used as an input pin from the Arduino.  <i>timer</i> can be optionally supplied and is used for associating timestamps with the data values.  If <i>timer</i> is not supplied, a universal Timer which is used throughout the program will be used.

<i>mode</i> specifies whether the sensor will measure in Celsius (C) or Fahrenheit (F).  The default value is MODE_C for Celsius.  MODE_F is for Fahrenheit.

### readValue
float <i>temperaturesensor</i>.readValue()

Returns the temperature measurement in Celsius (C) or Fahrenheit (F).

### setMode
void <i>temperaturesensor</i>.setMode(int <i>mode</i>)

Sets the sensor to either read in Celsius or Fahrenheit.  <i>mode</i> can be either MODE_C for Celsius or MODE_F for Fahrenheit.



