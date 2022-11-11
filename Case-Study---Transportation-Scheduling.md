# Case Study - Transportation Scheduling
## Problem Statement
Customer orders need to be delivered. Suitable trucks and drivers need to be assigned.
Drivers and trucks must meet certain mandatory requirements.
Additionally customers may specify additional requirements that drivers and trucks must meet
## Different Approaches
There are eight different approaches we could take:
1. Standard decision tables for all the rules and allow the inferencing mechanism to control the execution.
1. Standard decision tables for the core scheduling part but use functions to implement the rules about meeting requirements
1. Standard decision tables for the core scheduling part but use methods and polymorphism to implement the rules about meeting 
requirements
1. Every decision table is a function
1. Every decision table is a method
1. Every decision table is either a function or a method (no standard decision tables)
1. Mixture of standard decision tables, functions and methods
1. No decision tables of any kind

## Approach 1 Standard Decision Tables with Inferencing
All references are to objects and their attributes. All objects are “in scope” for all tables. That is they are global across all of the decision tables, but local to the entire decision.
![image](https://user-images.githubusercontent.com/116698180/200861940-7f973e22-558a-4587-bcec-2c8f1673f02a.png)
[see decision table detail](https://github.com/Gnorion/BizVR/wiki/Case-Study-Transportation-Scheduling-Approach-1-Standard-Decision-Tables-with-Inferencing)

## Approach 2 Functions and Standard Decision Tables
Standard tables handling the scheduling and optimization. Function tables are used to check that drivers and trucks meet any requirements.
![image](https://user-images.githubusercontent.com/116698180/200864537-48ddc95c-72ca-4144-863b-7b9c7a10c9c3.png)
[see decision table detail](https://github.com/Gnorion/BizVR/wiki/Case-Study-Transportation-Scheduling-Approach-2-Functions)

## Approach 3 Methods and Polymorphism and Standard Decision Tables
Instead of using functions (which are global and therefore must have unique names) we use methods which are local to the class for which they are defined and thus can have the same names. The context of the call will determine which particular implementation gets executed.
![image](https://user-images.githubusercontent.com/116698180/200746977-e7c6609e-81c2-4496-b77e-7694b0decd7e.png)
[see decision table detail](https://github.com/Gnorion/BizVR/wiki/Case-Study-Transportation-Scheduling-Approach-3-Methods-and-Polymorphism)

## Approach 4 Every Decision Table is Implemented as a Function
We use the same function tables as in approach 2 but the two standard tables are now implemented as pure functions. Because everything is driven by the function calls, inferencing plays no part in the execution.
![image](https://user-images.githubusercontent.com/116698180/201186786-36ed02e4-4980-4fde-b798-cc3c894959e5.png)
[see decision table detail](https://github.com/Gnorion/BizVR/wiki/Case-Study-Transportation-Scheduling-Approach-4-Pure-Functions)

## Approach 5 Every Decision Table is Implemented as a Method
![image](https://user-images.githubusercontent.com/116698180/201244696-8e8627ea-7cc1-4465-8ebc-03a1f76b408f.png)
