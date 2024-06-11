# Decision Trees
QUESTION: Do we want to provide a mechanism for defining and processing decision trees?

![image](https://user-images.githubusercontent.com/75703354/190879451-58b1fe88-9821-45fc-9b65-3ce049fac297.png) 

This is equivalent to this decision table:

![image](https://github.com/Gnorion/BizVR/assets/116698180/5f25049a-b243-4d6a-b4dc-20b721fb61d3)

But drawn that way there are a lot of missing rules such as
![image](https://github.com/Gnorion/BizVR/assets/116698180/9586da50-4c01-4a12-aaf6-7914094b144f)

Or this set of rules
```js
if gender=other then risk is unknown
if gender=male and skydiver=yes then risk is high
if gender=male and skydiver=no and age>=35 then risk is medium
```
etc
But since males don't get pregnant we might consider dividing the single table into one for males and one for females to avoid irrelevant conditions in each.

We could split the decision into two tables as follows:

![image](https://github.com/Gnorion/BizVR/assets/116698180/38da6d1b-aece-49b8-b818-b32a61a20951)

![image](https://github.com/Gnorion/BizVR/assets/116698180/092f4f7f-1d3e-403f-a51c-f88a2591762b)

Once the rules are split there are no missing rules.