The Series object is essentially a first-in first-out buffer and is meant to manipulate data over a small number of loop iterations.  Series provide utilities such as calculating the change or the average of previously entered values.  A normal usage would be to initialize a Series of a fixed size for a specific Sensor, then update the Series with a measurement from the Sensor in each iteration.  This way, several of the previous measurements from the Sensor are always available for manipulation.

## Constructor

* [Data.series](#series)

## Series Functions

* [<i>series</i>.update](#update) - add an element to <i>series</i>, removing the oldest element if <i>series</i> is full
* [<i>series</i>.ready](#ready) - check whether all available elements in <i>series</i> have been set.
* [<i>series</i>.get](#get) -
* [<i>series</i>.sum](#sum) -
* [<i>series</i>.average](#average) -
* [<i>series</i>.change](#change) -
* [<i>series</i>.averageChange](#averagechange) -
* [<i>series</i>.reset](#reset) -
* [<i>series</i>.print](#print) -
* [<i>series</i>.println](#println) -

### series
Series Data.series(int <i>size</i>)

Returns a Series with <i>size</i> element spaces available.  Elements are initialized to 0.