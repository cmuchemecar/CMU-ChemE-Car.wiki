The Timer is an object which provides utilities for monitoring different periods of time in the Arduino's control loop setting.  In addition to the program's internal timer which is started by calling [Data.beginTimer](), any number of Timer objects may be created to keep track of different timings in the program.  Additionally, Timers may be associated to Sensors, Actuators, or Measurements in order to use a specific timing with their associated data.

## Constructor
* [Data.timer](#timer)

## Timer Functions
* [<i>timer</i>.duration](#duration) - return the time in seconds since <i>timer</i> was last reset.
* [<i>timer</i>.reset](#reset) - reset <i>timer</i> back to zero.
* [<i>timer</i>.increment](#increment) - return the time of <i>timer</i> in seconds, then reset <i>timer</i>.
* [<i>timer</i>.print](#print) - print the time of <i>timer</i> in seconds to the serial console.
* [<i>timer</i>.println](#println) - print the time of <i>timer</i> in seconds to the serial console with a trailing newline.

### timer
Timer Data.timer()

Returns a Timer
