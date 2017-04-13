## General Functions

* [Data.print](#print) - print to serial console.
* [Data.println](#println) - print to serial console with a trailing newline.
* [Data.freeze](#freeze) - freeze the program until reset.
* [Data.beginSerial](#beginserial) - make the serial console available for i/o.
* [Data.beginTimer](#begintimer) - begin the program's internal timer.
* [Data.currentTime](#currenttime) - get the current time of the program's internal timer.
* [Data.timePrint](#timeprint) - print the current time to serial.
* [Data.timePrintln](#timeprintln) - print the current time to serial with a trailing newline.
* [Data.startBluetooth](#startbluetooth) - signal a bluetooth receiver to start recording data.
* [Data.stopBluetooth](#stopbluetooth) - signal a bluetooth receiver to stop recording data.
* [Data.debugBluetooth](#debugbluetooth) - send a debug message to be displayed by a bluetooth receiver.
* [Data.beginSD](#beginsd) - signal a connected SD card to begin recording data.

## Data Transfer
* [Data.display](#display)
* [Data.sendBluetooth](#sendbluetooth)
* [Data.sendSD](#sendsd)

## Utility Functions
* [Data.floatToString](#floattostring) - convert a float to a string.
* [Data.DataLine](#dataline) - return the standard formatted output for a sensor
* [Data.MillisToSeconds](#millistoseconds) - convert milliseconds to seconds
* [Data.SecondsToMillis](#secondstomillis) - convert seconds to milliseconds
* [Data.Scale](#scale) - return a scaled voltage value based on a raw analog reading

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

Returns the current time of the program's internal timer in seconds.  This value is time since [Data.beginTimer](#begintimer) was called.

### timePrint
void Data.timePrint(<i>dec</i>)

Prints the current time in seconds to the serial console.  A decimal precision <i>dec</i> can be supplied.  The default value for <i>dec</i> is 3.


### timePrintln
void Data.timePrintln(<i>dec</i>)

Prints the current time in seconds to the serial console with a trailing newline.  A decimal precision <i>dec</i> can be supplied.  The default value for <i>dec</i> is 3.

### startBluetooth
void Data.startBluetooth()

Signals a bluetooth receiver to start collecting data.  Multiple sensors' values can be sent using [<i>sensor</i>.sendBluetooth](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/Sensor#sendbluetooth).  The bluetooth connection must be stopped using [Data.stopBluetooth](#stopbluetooth) after all data for a single trial has been collected.

### stopBluetooth
void Data.stopBluetooth()

Signals a bluetooth receiver to stop collecting data.  This function must be called after all data for a single trial has been collected.

### debugBluetooth
void Data.debugBluetooth(String <i>str</i>)

Sends a debug message which will be printed by a bluetooth receiver.  This message is not recorded as data.  

### beginSD
void Data.beginSD(int <i>pin</i>)

Signals a connected SD card to start collecting data.  Multiple sensors' values can be sent using [Data.sendSD](https://github.com/cmuchemecar/CMU-ChemE-Car/wiki/Data#sendsd).  The SD connection does not need to be stopped.

### display
* void Data.display(Sensor <i>sensor</i>)

### floatToString
String Data.floatToString(float <i>x</i>, int <i>dec</i>)

Converts a float to a string using a decimal precision <i>dec</i>.  The default value for <i>dec</i> is 3.
