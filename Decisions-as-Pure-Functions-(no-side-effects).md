# Decisions as Pure Functions (no side effects)
It is possible to create a decision where all the decision tables are pure functions
* No assignment statements are used 
* The decision is entirely side-effect free
* The output is specified as a function of the inputs 
* The value will be returned from that function
* Functions can safely be executed in parallel
* Evaluation starts at the output function and works backwards through the other function calls
* The only named values are the inputs

![image](https://user-images.githubusercontent.com/116698180/198858864-c5e2a65b-b3c0-484a-ac4e-f6c3b4fc3656.png)

The inputs x and y could be values, objects or collections

The function f(x,y) defined as a decision table might look like this:

![image](https://user-images.githubusercontent.com/116698180/198858889-91217469-2342-4b98-ab57-bcaaea0ff084.png)

Instead of referring to variable names in the conditions it makes further calls to two functions g(x) and h(y) that will return values.

Function g(x) is defined as a decision table looks like this:

![image](https://user-images.githubusercontent.com/116698180/198858902-6be52472-75fd-467e-b76e-d587119ff9b9.png)

Function h(y) is defined as a decision table looks like this:

![image](https://user-images.githubusercontent.com/116698180/198858911-795bc83b-adf4-40f1-bdca-af479f234e00.png)

# Validation
The validator also works when decision tables are defined this way.

For example it identifies these missing rules in the various functions

MISSING RULES
1. if y in(1..2) then result not specified in ruleset h(y) (RS202)
1. if y<1 then result not specified in ruleset h(y) (RS202)
1. if y>2 then result not specified in ruleset h(y) (RS202)
1. if g(x)='g1' and h(y)='h2' then result not specified in ruleset f(x,y) (RS200)
1. if g(x)='g2' and h(y)='h1' then result not specified in ruleset f(x,y) (RS200)",

