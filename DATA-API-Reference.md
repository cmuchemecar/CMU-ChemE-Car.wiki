##General Functions

* [Data.print](#Data.print) - print to serial console.
* [Data.println](#Data.println) - print to serial console with a trailing newline.
* [Data.freeze](#Data.freeze) - freeze the program until reset.
* [Data.beginSerial](#Data.beginSerial) - make the serial console available for i/o.
* [Data.beginTimer](#Data.beginTimer) - begin the program's internal timer.
* [Data.currentTime](#Data.currentTime) - get the current time of the program's internal timer.

###Data.print
* void Data.print()
* void Data.print(String str)
* void Data.print(int x)
* void Data.print(float x, int dec)

Prints the supplied String, int, or float to the serial console.  If the value is a float, a decimal precision <i>dec</i> must be supplied.  The default value for <i>dec</i> is 3.

###Data.println
* void Data.println()
* void Data.println(String str)
* void Data.println(int x)
* void Data.println(float x, int dec)

Prints the supplied String, int, or float to the serial console with a trailing newline.  If the value is a float, a decimal precision <i>dec</i> must be supplied.  The default value for <i>dec</i> is 3.

###Data.freeze
void Data.freeze()

Freezes the program indefinitely.  The program will not rerun until the Arduino is reset.