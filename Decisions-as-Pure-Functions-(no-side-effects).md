# Decisions as Pure Functions (no side effects)
It is possible to create a decision where all the decision tables are pure functions

[[Example of a Decision Using Functions and Methods]]

* No assignment statements are used 
* The decision is entirely side-effect free
* The output is specified as a function of the inputs 
* The value will be returned from that function
* Functions can safely be executed in parallel
* Evaluation starts at the output function and works backwards through the other function calls
* The only named values are the inputs



![image](https://user-images.githubusercontent.com/116698180/198886602-8eee134b-7f76-433e-b65a-9497302f88fe.png)

The inputs x and y could be values, objects or collections

## Function f(x,y) defined as a decision table:

![image](https://user-images.githubusercontent.com/116698180/198886382-9be4ff7e-3168-4e54-a9ea-b8c822401629.png)

Instead of referring to variable names in the conditions it makes further calls to two functions g(x) and h(y) that will return values.

## Function g(x) defined as a decision table:

![image](https://user-images.githubusercontent.com/116698180/198886414-cbf03eca-99a1-4553-9e55-b873b440e47b.png)

## Function h(y) defined as a decision table:

![image](https://user-images.githubusercontent.com/116698180/198886431-ed307e49-6368-46f9-b0db-8f594f6f4059.png)

## Validation
The validator also works when decision tables are defined this way.

For example it identifies these missing rules in the various functions

MISSING RULES
1. if y in(1..2) then result not specified in ruleset h(y) (RS202)
1. if y<1 then result not specified in ruleset h(y) (RS202)
1. if y>2 then result not specified in ruleset h(y) (RS202)
1. if g(x)='g1' and h(y)='h2' then result not specified in ruleset f(x,y) (RS200)
1. if g(x)='g2' and h(y)='h1' then result not specified in ruleset f(x,y) (RS200)",

# Using Instance Methods
![image](https://user-images.githubusercontent.com/116698180/199062549-fcd60494-f488-4a34-a418-3922bef3b67d.png)
