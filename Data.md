## General Functions

* [Data.print](#print) - print to the serial console.
* [Data.println](#println) - print to the serial console with a trailing newline.
* [Data.freeze](#freeze) - freeze the program until reset.
* [Data.beginSerial](#beginserial) - make the serial console available for i/o.
* [Data.beginTimer](#begintimer) - begin the program's internal timer.
* [Data.currentTime](#currenttime) - get the current time of the program's internal timer.
* [Data.timePrint](#timeprint) - print the current time to the serial console.
* [Data.timePrintln](#timeprintln) - print the current time to the serial console with a trailing newline.
* [Data.startBluetooth](#startbluetooth) - signal a bluetooth receiver to start recording data.
* [Data.stopBluetooth](#stopbluetooth) - signal a bluetooth receiver to stop recording data.
* [Data.debugBluetooth](#debugbluetooth) - send a debug message to be displayed by a bluetooth receiver.
* [Data.beginSD](#beginsd) - signal a connected SD card to begin recording data.

## Data Transfer
* [Data.display](#display) - display information about an object to the serial console.
* [Data.sendBluetooth](#sendbluetooth) - send information about an object to a bluetooth receiver.
* [Data.sendSD](#sendsd) - send information about an object to an SD card.

## Utility Functions
* [Data.floatToString](#floattostring) - convert a float to a string.
* [Data.dataLine](#dataline) - return the standard formatted output for a Sensor, Actuator, or Measurement.
* [Data.millisToSeconds](#millistoseconds) - convert milliseconds to seconds.
* [Data.secondsToMillis](#secondstomillis) - convert seconds to milliseconds.
* [Data.scale](#scale) - return a scaled voltage value based on a raw analog reading.

### print
* void Data.print()
* void Data.print(String <i>str</i>)
* void Data.print(int <i>x</i>)
* void Data.print(float <i>x</i>, int <i>dec</i>)

Prints the supplied String, int, or float to the serial console.  If the value is a float, a decimal precision <i>dec</i> must be supplied.  The default value for <i>dec</i> is 3.

### println
* void Data.println()
* void Data.println(String <i>str</i>)
* void Data.println(int <i>x</i>)
* void Data.println(float <i>x</i>, int <i>dec</i>)

Prints the supplied String, int, or float to the serial console with a trailing newline.  If the value is a float, a decimal precision <i>dec</i> can be supplied.  The default value for <i>dec</i> is 3.

### freeze
void Data.freeze()

Freezes the program indefinitely.  The program will not rerun until the Arduino is reset.

### beginSerial
void Data.beginSerial(int <i>baud</i>)

Makes the serial console available for use at a specified baudrate <i>baud</i>.  The default value for <i>baud</i> is 9600.

### beginTimer
void Data.beginTimer()

Starts the program's internal timer.  Subsequent calls to [Data.currentTime](#currenttime) are based on when this function is called.

### currentTime
float Data.currentTime()

Returns the current time of the program's internal timer in seconds.  This value is the time since [Data.beginTimer](#begintimer) was called.

### timePrint
void Data.timePrint(int <i>dec</i>)

Prints the current time in seconds to the serial console.  A decimal precision <i>dec</i> can be supplied.  The default value for <i>dec</i> is 3.


### timePrintln
void Data.timePrintln(int <i>dec</i>)

Prints the current time in seconds to the serial console with a trailing newline.  A decimal precision <i>dec</i> can be supplied.  The default value for <i>dec</i> is 3.

### startBluetooth
void Data.startBluetooth()

Signals a bluetooth receiver to start collecting data.  Multiple values from Sensors, Actuators, or Measurements can be sent using [Data.sendBluetooth](#sendbluetooth).  The bluetooth connection must be stopped using [Data.stopBluetooth](#stopbluetooth) after all data for a single trial has been collected.

### stopBluetooth
void Data.stopBluetooth()

Signals a bluetooth receiver to stop collecting data.  This function must be called after all data for a single trial has been collected.

### debugBluetooth
* void Data.debugBluetooth(String <i>str</i>)
* void Data.debugBluetooth(int <i>x</i>)
* void Data.debugBluetooth(float <i>x</i>, int <i>dec</i>)

Sends the provided String, int, or float as a debug message which will be printed by a bluetooth receiver.  If the value is a float, a decimal precision <i>dec</i> can be supplied.  The default value for <i>dec</i> is 3.  This message is not recorded as data.  The message must not contain a colon ":".

### beginSD
void Data.beginSD(int <i>pin</i>)

Signals a connected SD card to start collecting data.  Multiple values from Sensors, Actuators, or Measurements can be sent using [Data.sendSD](#sendsd).  The SD connection does not need to be stopped.

### display
* void Data.display(Sensor* <i>sensor</i>, int <i>timeDec</i>, int <i>valueDec</i>)
* void Data.display(Actuator* <i>actuator</i>, int <i>timeDec</i>, int <i>valueDec</i>)
* void Data.display(Measurement* <i>measurement</i>, int <i>timeDec</i>, int <i>valueDec</i>)

Prints information about <i>sensor</i>, <i>actuator</i>, or <i>measurement</i> to the serial console.  The standard format for this data is "NAME: TIME, VALUE".  For a Sensor, the Sensor will be read and its current value and read time will be used.  For an Actuator or Measurement, the most recently updated value and update time will be used.  The type of data shown is the same as what is returned by each object's respective getValue function.  The decimal precision of the time and value may be specified by <i>timeDec</i> and <i>valueDec</i> respectively.  The default value for both <i>timeDec</i> and <i>valueDec</i> is 3.

### sendBluetooth
* void Data.sendBluetooth(Sensor* <i>sensor</i>, int <i>timeDec</i>, int <i>valueDec</i>)
* void Data.sendBluetooth(Actuator* <i>actuator</i>, int <i>timeDec</i>, int <i>valueDec</i>)
* void Data.sendBluetooth(Measurement* <i>measurement</i>, int <i>timeDec</i>, int <i>valueDec</i>)

Sends information about <i>sensor</i>, <i>actuator</i>, or <i>measurement</i> to a bluetooth receiver.  The standard format for this data is "NAME: TIME, VALUE".  For a Sensor, the Sensor will be read and its current value and read time will be used.  For an Actuator or Measurement, the most recently updated value and update time will be used.  The type of data shown is the same as what is returned by each object's respective getValue function.  The decimal precision of the time and value may be specified by <i>timeDec</i> and <i>valueDec</i> respectively.  The default value for both <i>timeDec</i> and <i>valueDec</i> is 3.

### sendSD
* void Data.sendSD(Sensor* <i>sensor</i>, int <i>timeDec</i>, int <i>valueDec</i>)
* void Data.sendSD(Actuator* <i>actuator</i>, int <i>timeDec</i>, int <i>valueDec</i>)
* void Data.sendSD(Measurement* <i>measurement</i>, int <i>timeDec</i>, int <i>valueDec</i>)

Sends information about <i>sensor</i>, <i>actuator</i>, or <i>measurement</i> to an SD card.  The standard format for this data is "NAME: TIME, VALUE".  For a Sensor, the Sensor will be read and its current value and read time will be used.  For an Actuator or Measurement, the most recently updated value and update time will be used.  The type of data shown is the same as what is returned by each object's respective getValue function.  The decimal precision of the time and value may be specified by <i>timeDec</i> and <i>valueDec</i> respectively.  The default value for both <i>timeDec</i> and <i>valueDec</i> is 3.

### floatToString
String Data.floatToString(float <i>x</i>, int <i>dec</i>)

Converts a float to a string using a decimal precision <i>dec</i>.  The default value for <i>dec</i> is 3.

### dataLine
String Data.dataLine(String <i>name</i>, String <i>time</i>, String <i>value</i>)

Returns the standard representation of a data line, which is "NAME: TIME, VALUE", as a String.

### millisToSeconds
float Data.millisToSeconds(unsigned long <i>ms</i>)

Converts milliseconds to seconds.

### secondsToMillis
unsigned long Data.secondsToMillis(float <i>s</i>)

Converts seconds to milliseconds.

### scale
float Data.scale(float <i>value</i>, float <i>max</i>)

Scales a provided raw analog value <i>value</i>, which is between 0 and 1023, linearly to a voltage between 0 and <i>max</i>.  The default value for <i>max</i> is 5 which represents the Arduino's maximum voltage, 5V.