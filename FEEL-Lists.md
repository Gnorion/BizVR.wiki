Lists
FEEL has list literals that you can use to create lists of items. A list in FEEL is represented by a comma-separated list of values enclosed in square brackets. The DMN specification currently does not provide an explicit way of declaring a variable as a list

Example:
```
[ 2, 3, 4, 5 ]
```
All lists in FEEL contain elements of the same type and are immutable. Elements in a list can be accessed by index, where the first element is 1. Negative indexes can access elements starting from the end of the list so that -1 is the last element.

For example, the following expression returns the second element of a list x:
```
x[2]
```
The following expression returns the second-to-last element of a list x:
```
x[-2]
```
Elements in a list can also be counted by the function count, which uses the list of elements as the parameter.

For example, the following expression returns 4:
```
count([ 2, 3, 4, 5 ])
```