# Decision Trees
QUESTION: Do we want to provide a mechanism for defining and processing decision trees?

![image](https://user-images.githubusercontent.com/75703354/190879451-58b1fe88-9821-45fc-9b65-3ce049fac297.png) 

This is equivalent to this decision table:

![image](https://user-images.githubusercontent.com/75703354/190879600-09909e2e-bbaa-4206-9100-17663c23fab9.png)

Or this set of rules
```js
if gender=other then risk is unknown
if gender=male and skydiver=yes then risk is high
if gender=male and skydiver=no and age>=35 then risk is medium
```
etc
But since males don't get pregnant we might consider dividing the single table into one for males and one for females to avoid irrelevant conditions in each.