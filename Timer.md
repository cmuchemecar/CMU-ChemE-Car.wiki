The Timer is an object which provides utilities for monitoring different periods of time in the Arduino's control loop setting.  In addition to the program's internal timer which is started by calling [Data.beginTimer](), any number of Timer objects may be created to keep track of different timings in the program.  Additionally, Timers may be associated to Sensors, Actuators, or Measurements in order to use a specific timing with their associated data.

## Constructor
* [Data.timer](#timer)

## Timer Functions
* [<i>timer</i>.duration](#duration) - 
* [<i>timer</i>.reset](#reset) -
* [<i>timer</i>.increment](#increment) -
* [<i>timer</i>.print](#print) -
* [<i>timer</i>.println](#println) -

### timer
Timer Data.timer()
