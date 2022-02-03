The Graph object is an abstract class, holding at the time of writing this, Bar and Line Graphs.
## Fields
- **Data:** List of *GraphLine*s; Holds values of each, including length for rendering.
## Methods
### Add
**Inputs** Int32 (Should be double, the fuck?)

This is identical to adding to the list inside the class, but it is recommended to use as it automatically calls `Update()`.
### indexer [int index]
Functional as Data[index].
### Update
Default command for (mostly) every action that you do with graphs, adds lengths to values and sorts them by size, ascending.
### BaseString
Returns base instead of derived `ToString()`
### ToString
Overridden string, returns a graph of the specified type if it is derived. See derived classes below to see which result you will be getting. If no override `ToString()` is found, it goes through all values in field: Data.
### Convert\<T>
**Inputs:** Graph, T = Desired Graph

Inputs specified graph and turns it into another graph type.

**Accepted Values:**
- BarGraph
- PointGraph
```
PointGraph foo = Graph.Convert<PointGraph>(new BarGraph(new double[] {2, 5}, 10));
```
## Properties
### HeightLength
Measures the height that the graph goes through, the value is the amount of characters it will take up vertically.
### AmountPerLengthPoint
An array of `double` values, primarily used with graphs and not used as an actual variable. These are the results of the minimum value and the max value of the array, split between HeightLength.
# Derived Classes
## BarGraph
### ToString
Returns a bar graph with the values within it.
## PointGraph

# Struct : GraphLine
Holds a `double` value and a `uint` length value
- **Value:** double; Holds a specified value
- **Length:** uint; Matters only in graphs, specifies what position it is in.
- **Name:** string?; Optional Value, not implemented yet, but works.
### ToString
Returns a string of a named value and length

`Value: {value}, Length: {length}`
