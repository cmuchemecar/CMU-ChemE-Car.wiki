The Series object is essentially a first-in first-out buffer and is meant to manipulate data over a small number of loop iterations.  Series provide utilities such as calculating the change or the average of previously entered values.  A normal usage would be to initialize a Series of a fixed size for a specific Sensor, then update the Series with a measurement from the Sensor in each iteration.  This way, several of the previous measurements from the Sensor are always available for manipulation.

## Constructor

* [Data.series](#series)

## Series Functions

* [<i>series</i>.update](#update) - add a value to <i>series</i>, removing the oldest value if <i>series</i> is full.
* [<i>series</i>.ready](#ready) - check whether all available values in <i>series</i> have been set.
* [<i>series</i>.get](#get) - get the value at a specific index of <i>series</i>.
* [<i>series</i>.sum](#sum) - compute the sum of all or part of the values in <i>series</i>.
* [<i>series</i>.average](#average) - compute the average of all or part of the value in <i>series</i>.
* [<i>series</i>.change](#change) - compute the change between the two most recent values in <i>series</i>.
* [<i>series</i>.averageChange](#averagechange) - compute the change between two averages in <i>series</i>.
* [<i>series</i>.reset](#reset) - clear all values in <i>series</i> by setting them to 0.
* [<i>series</i>.print](#print) - print all the values of <i>series</i> to the serial console.
* [<i>series</i>.println](#println) - print all the values of <i>series</i> to the serial console with a trailing newline.

### series
Series Data.series(int <i>size</i>)

Returns a Series with <i>size</i> spaces available.  Values are initialized to 0.

### update
void <i>series</i>.update(float <i>x</i>)

Adds the value <i>x</i> to <i>series</i>.  If <i>series</i> is full, removes the oldest value.

### ready
bool <i>series</i>.ready()

Returns true if all available values in <i>series</i> have been updated, otherwise returns false.

### get
float <i>series</i>.get(int <i>i</i>)

Returns the value at index <i>i</i> of <i>series</i> where index 0 corresponds to the most recently updated value.  Returns 0 for values out of range.

### sum
* float <i>series</i>.sum()
* float <i>series</i>.sum(int <i>num</i>)
* float <i>series</i>.sum(int <i>start</i>, int <i>num</i>)

Returns the sum of the values in <i>series</i>.  The default function sums all values.  <i>num</i> is used to indicate the number of values to be summed, starting with the most recently updated value.  The most recently updated value has an index of 0, and <i>start</i> is used to set a different index as the start of the sum.  Returns 0 for values out of range.

### average
* float <i>series</i>.average()
* float <i>series</i>.average(int <i>num</i>)
* float <i>series</i>.average(int <i>start</i>, int <i>num</i>)

Returns the average of the values in <i>series</i>.  The default function averages all values.  <i>num</i> is used to indicate the number of values to be averaged starting with the most recently updated value.  The most recently updated value has an index of 0, and <i>start</i> is used to set a different index as the start of the average.  Returns 0 for values out of range.

### change
float <i>series</i>.change()

Returns the change from the second most recent value to the most recent value, which is the most recent value minus the second most recent value.

### averageChange
float <i>series</i>.averageChange(int <i>num</i>)

Returns the change from the average of the second most recent <i>num</i> values to the average of the most recent <i>num</i> values, which is the average of the most recent <i>num</i> values minus the second most recent <i>num</i> values.  Returns 0 for values out of range.

### reset
void <i>series</i>.reset()

Resets <i>series</i> by clearing all values, or setting them to 0.

### print
void <i>series</i>.print()

Prints a space separated list of all the values in <i>series</i> to the serial console.

### println
void <i>series</i>.println()

Prints a space separated list of all the values in <i>series</i> to the serial console with a trailing newline.