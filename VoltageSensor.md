The Voltage sensor is based on a voltage divider which scales the input voltage to a value readable to the Arduino.

## Constructor
* [Data.voltageSensor](#voltagesensor)

## VoltageSensor Functions
* [<i>voltagesensor</i>.readValue](#readvalue) - return the input voltage in volts (V).

### voltageSensor
VoltageSensor Data.voltageSensor(String <i>name</i>, byte <i>pin</i>, [Timer](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/Timer) <i>timer</i>, float <i>R1</i>, float <i>R2</i>)

Returns a VoltageSensor.  <i>name</i> is the name for the unique sensor and <i>pin</i> is the pin to be used as an input pin from the Arduino.  <i>timer</i> can be optionally supplied and is used for associating timestamps with the data values.  If <i>timer</i> is not supplied, a universal Timer which is used throughout the program will be used.  

<i>R1</i> is the resistor value in Ohms (Ω) on the input voltage high side, and <i>R2</i> is the resistor value in ohms on the input voltage low side.  Therefore, the maximum measurable voltage is ((<i>R1</i> + <i>R2</i>) / <i>R2</i>) times the maximum Arduino voltage, 5V.

### readValue
float <i>voltagesensor</i>.readValue()

Returns the total input voltage from low to high in volts (V).

