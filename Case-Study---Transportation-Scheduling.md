# Case Study - Transportation Scheduling
## Problem Statement
Customer orders need to be delivered. Suitable trucks and drivers need to be assigned.
Drivers and trucks must meet certain mandatory requirements.
Additionally customers may specify additional requirements that drivers and trucks must meet
## Different Approaches
There are three different approaches we could take:
1. We can create standard decision tables for all the rules and allow the inferencing mechanism to control the execution.
1. We can implement the core scheduling part with standard decision tables but use functions to implement the rules about meeting requirements
1. We can implement the core scheduling part with standard decision tables but use methods and polymorphism to implement the rules about meeting 
requirements
1. We can implement every decision table as a function

## Approach 1 Standard Decision Tables with Inferencing
![image](https://user-images.githubusercontent.com/116698180/200861940-7f973e22-558a-4587-bcec-2c8f1673f02a.png)
[see decision table detail](https://github.com/Gnorion/BizVR/wiki/Case-Study-Transportation-Scheduling-Approach-1-Standard-Decision-Tables-with-Inferencing)

## Approach 2 Functions and Standard Decision Tables
![image](https://user-images.githubusercontent.com/116698180/200864537-48ddc95c-72ca-4144-863b-7b9c7a10c9c3.png)
[see decision table detail](https://github.com/Gnorion/BizVR/wiki/Case-Study-Transportation-Scheduling-Approach-2-Functions)

## Approach 3 Methods and Polymorphism and Standard Decision Tables
![image](https://user-images.githubusercontent.com/116698180/200746977-e7c6609e-81c2-4496-b77e-7694b0decd7e.png)
[see decision table detail](https://github.com/Gnorion/BizVR/wiki/Case-Study-Transportation-Scheduling-Approach-3-Methods-and-Polymorphism)

## Approach 4 Every Decision Table is Implemented as a Function
We use the same function tables as in approach 2 but the two standard tables are now implemented as pure functions
![image](https://user-images.githubusercontent.com/116698180/201186786-36ed02e4-4980-4fde-b798-cc3c894959e5.png)
[see decision table detail](https://github.com/Gnorion/BizVR/wiki/Case-Study-Transportation-Scheduling-Approach-4-Pure-Functions)