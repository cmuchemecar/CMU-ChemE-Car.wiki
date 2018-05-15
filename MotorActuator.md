The Motor actuator is based on a TIP120 transistor which is used to control a load on the motor.

## Constructor
* [Data.motorActuator](#motoractuator)

## MotorActuator Functions
* [<i>motoractuator</i>.readValue](#readvalue) - return the state of the actuator, 1.0 for on and 0.0 for off.
* [<i>motoractuator</i>.start](#readvalue) - start the actuator, allowing the load to spin the motor.
* [<i>motoractuator</i>.stop](#readvalue) - stop the actuator, preventing the load from turning the motor.

### motorActuator
MotorActuator Data.motorActuator(String <i>name</i>, byte <i>pin</i>, [Timer](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/Timer) <i>timer</i>)

Returns a MotorActuator .  <i>name</i> is the name for the unique actuator and <i>pin</i> is the pin to be used as an output pin from the Arduino.  <i>timer</i> can be optionally supplied and is used for associating timestamps with the data values.  If <i>timer</i> is not supplied, a universal Timer which is used throughout the program will be used.  

### readValue
float <i>motoractuator</i>.readValue()

Returns the state of the motor. 1.0 indicates that the motor is on, and 0.0 indicates that the motor is off.

### start
float <i>motoractuator</i>.start()

Start the actuator.  If an external load of appropriate strength is connected, the motor will spin.

### stop
float <i>motoractuator</i>.stop()

Stop the actuator.  The motor will stop spinning.

