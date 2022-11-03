# Decision Tables Rules about different Types
Decision tables can be
* Standard Decision Tables - operate on single values or objects
* Pattern Matching Decision Tables - operate on collections of values or objects
* Functions - which operate on input arguments to produce a return value
* Class Methods - which operate on an entire class of objects
* Instance methods - which operate on a single instance of a class

The behavior of a decision table depends on what type it is

Type of Table|Inputs|outputs
-|-|-
Decision Table|determined by the values tested in conditions or referenced in actions|determined by the assignment statements in the actions.
Function|specified in the arguments to the function. A function may only use values formally passed in. Any assignment statements can only refer to local variables within the scope of the function|specified as return values