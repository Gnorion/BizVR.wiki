# Decisions as Pure Functions (no side effects)
It is possible to create a decision where all the decision tables are pure functions
* No assignment statements are used 
* The decision is entirely side-effect free.
* The output is specified as a function. 
* The value will be returned from that function.
* Functions can safely be executed in parallel

![image](https://user-images.githubusercontent.com/116698180/198858864-c5e2a65b-b3c0-484a-ac4e-f6c3b4fc3656.png)



The function f(x,y) defined as a decision table would look like this:

![image](https://user-images.githubusercontent.com/116698180/198858889-91217469-2342-4b98-ab57-bcaaea0ff084.png)

Instead of referring to variable names in the conditions it makes further calls to two functions (g(x) and h(y) that will return values.

Function g(x) is defined as a decision table looks like this:

![image](https://user-images.githubusercontent.com/116698180/198858902-6be52472-75fd-467e-b76e-d587119ff9b9.png)

Function h(y) is defined as a decision table looks like this:

![image](https://user-images.githubusercontent.com/116698180/198858911-795bc83b-adf4-40f1-bdca-af479f234e00.png)



