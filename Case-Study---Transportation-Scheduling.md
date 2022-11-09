# Case Study - Transportation Scheduling
## Problem Statement
Customer orders need to be delivered. Suitable trucks and drivers need to be assigned.
Drivers and trucks must meet certain mandatory requirements.
Additionally customers may specify additional requirements that drivers and trucks must meet
## Different Approaches
There are three different approaches we could take:
1. We can create standard decision tables for all the rules and allow the inferencing mechanism to control the execution.
1. We can implement the core scheduling part with standard decision tables but use functions to implement the rules about meeting requirements
1. We can implement the core scheduling part with standard decision tables but use methods and polymorphism to implement the rules about meeting requirements
## Approach 1 Standard Decision Tables with Inferencing
![image](https://user-images.githubusercontent.com/116698180/200746436-cf42374e-0616-4845-abb2-1f77b00091c1.png)
[see decision table detail](https://github.com/Gnorion/BizVR/wiki/Case-Study-Transportation-Scheduling-Approach-1-Standard-Decision-Tables-with-Inferencing)
## Approach 2 Functions
![image](https://user-images.githubusercontent.com/116698180/200747178-0ef2c5f7-6742-49ba-b6be-b4ec89b35cca.png)
[see decision table detail](https://github.com/Gnorion/BizVR/wiki/Case-Study-Transportation-Scheduling-Approach-2-Functions)
## Approach 3 Methods and Polymorphism

![image](https://user-images.githubusercontent.com/116698180/200746977-e7c6609e-81c2-4496-b77e-7694b0decd7e.png)
[see decision table detail](https://github.com/Gnorion/BizVR/wiki/Case-Study-Transportation-Scheduling-Approach-3-Methods-and-Polymorphism)