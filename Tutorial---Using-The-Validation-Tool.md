# Tutorial   Using The Validation Tool
* Now that you have created some rules, the question arises: do they contain any errors?
* There are a number of things that can be wrong with the rules
* There could be conflicting rules - i.e. two rules that produce different results when given the same inputs.
* There could be missing rules - i.e. there may be some combinations of the input values for which your rules do not produce any output. 
* There could be redundancies in your rules - i.e. its possible that one rule may already perform the function of many other rules

You can invoke the validator using this button 
![image](https://github.com/Gnorion/BizVR/assets/116698180/e567c326-b459-4de8-9222-4a68bb06fcd0)
The validation results will now appear as tabs at the bottom of the screen (to see the underlying json click the 
![image](https://github.com/Gnorion/BizVR/assets/116698180/b004525b-258f-490b-bfc6-1efeb815a592)
 button on the right.

![image](https://github.com/Gnorion/BizVR/assets/116698180/848f39ab-cafe-4f12-adf6-72f84d3ea407)
## SUMMARY TAB
The summary will look something like this

![image](https://github.com/Gnorion/BizVR/assets/116698180/e87bb6b2-a15b-4f4a-8f6d-3b821c87d530)
## CONSISTENCY TAB
![image](https://github.com/Gnorion/BizVR/assets/116698180/d636dba2-dcb1-44e3-b71e-68962a84a229)
## COMPLETENESS TAB
![image](https://github.com/Gnorion/BizVR/assets/116698180/5adfd991-59e4-48fc-bb7a-6b667580ecda)
## INPUT/OUTPUT
![image](https://github.com/Gnorion/BizVR/assets/116698180/18841067-ae08-45a3-8305-18a52c7131fd)
## RULES
![image](https://github.com/Gnorion/BizVR/assets/116698180/809bd404-fe15-4ee9-beeb-d40f6aca1e36)
## STATISTICS
![image](https://github.com/Gnorion/BizVR/assets/116698180/8b42913d-2a7c-4d12-9f9e-9510ba284007)

## JSON REPORT FILE
There are a number of sections
## 1 Summary
The first section will look something like this and gives a quick summary of the state of your decision.
![image](https://github.com/Gnorion/BizVR/assets/116698180/5a38a310-18bb-4002-8c15-29b8611b79c0)


### 2 Conflict Section
This section will list and items that may cause problems.
For example

![image](https://github.com/Gnorion/BizVR/assets/116698180/01b4cb9d-a98f-4eef-b84f-52b758149bae)

### 3 Missing Rules
This section will list any rules that appear to be missing from the rule model.
It means that for the combinations of conditions listed your decision will not return a result.
If these combinations of conditions are important then you need to add rules to handle them.

![image](https://github.com/Gnorion/BizVR/assets/116698180/3514d181-2163-4e43-bb46-6999d8bd1ebd)

![image](https://github.com/Gnorion/BizVR/assets/116698180/534a7a74-e0f4-4d35-8921-2ed29f88f090)

### 4 Statistics
This section shows how many of each kind of object you have in your model

![image](https://github.com/Gnorion/BizVR/assets/116698180/09e3a265-9831-423b-91c1-719bf0f3051a)

### 5 Test Cases
This section lists all the test cases that you should consider running to prove that your rules produce the correct answers

![image](https://github.com/Gnorion/BizVR/assets/116698180/1f3a7267-dfee-4152-ab68-d7b8c4c48bc8)



**EVENTUALLY**
Once the VV engine has been invoked anything that seems to be a problem will be highlighted in red.
Hovering over a highlighted object will pop up a more detailed explanations

[[Validation Engine as a standalone Aion app]]