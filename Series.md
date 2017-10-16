The Series object is essentially a first-in first-out buffer and is meant to manipulate data over a small number of loop iterations.  Series provide utilities such as calculating the change or the average of previously entered values.  A normal usage would be to initialize a Series of a fixed size for a specific Sensor, then update the Series with a measurement from the Sensor in each iteration.  This way, several of the previous measurements from the Sensor are always available for manipulation.

## Constructor

* [Data.series](#series)

## Series Functions

* [<i>series</i>.update](#update) - add an element to <i>series</i>, removing the oldest element if <i>series</i> is full
* [<i>series</i>.ready](#ready) - check whether all available elements in <i>series</i> have been set.
* [<i>series</i>.get](#get) - get the value at a specific index of <i>series</i>.
* [<i>series</i>.sum](#sum) - compute the sum of all or part of the values in <i>series</i>.
* [<i>series</i>.average](#average) - compute the average of all or part of the value in <i>series</i>.
* [<i>series</i>.change](#change) - compute the change between the two most recent values in <i>series</i>.
* [<i>series</i>.averageChange](#averagechange) - compute the change between the averages of two groups of values in <i>series</i>.
* [<i>series</i>.reset](#reset) - clear all values in <i>series</i> by setting them to 0.
* [<i>series</i>.print](#print) - print all the values of <i>series</i> to the serial console.
* [<i>series</i>.println](#println) - print all the values of <i>series</i> to the serial console with a trailing newline.

### series
Series Data.series(int <i>size</i>)

Returns a Series with <i>size</i> element spaces available.  Elements are initialized to 0.

### update


### ready

### get

### sum

### average

### change

### averagechange

### reset

### print

### println