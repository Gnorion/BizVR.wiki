# Testing Example
Suppose we have a decision like this which takes five inputs (a,b,d,p,q) and produces a single result:

![image](https://github.com/Gnorion/BizVR/assets/75703354/d823df13-dc15-489f-b35f-7c62f783593a)

The decision tables are:

DT1: 
![image](https://github.com/Gnorion/BizVR/assets/75703354/cb16e26e-84fe-4a2e-92b5-329667a220c1)

DT2:
![image](https://github.com/Gnorion/BizVR/assets/75703354/aa42d587-d7a3-47de-b44d-c05752d81e17)

DT3:
![image](https://github.com/Gnorion/BizVR/assets/75703354/4deeb797-5fe5-430c-9298-c9792dd77bef)

DT4:
![image](https://github.com/Gnorion/BizVR/assets/75703354/7396784d-216d-4701-b6ad-4550b9ae8814)

DT5:
![image](https://github.com/Gnorion/BizVR/assets/75703354/9e128201-7c43-48e0-b8f8-dcbcb69ded9a)

We can see that each of the five input variables has two possible values being tested in the rules.
This means there are 2x2x2x2x2=32 different combinations of the input values.

If we run all these test cases these are the results we will get. You can see that in some cases the result was not determined.

![image](https://github.com/Gnorion/BizVR/assets/75703354/ea5dcec4-6fea-4396-8205-9823aacaf105)

We can identify the problem in a couple of ways:
1. Look for missing rules using the validation engine. It will tell us:
```
There are 2 missing rules
if e='e1' and s='s2' then result not specified in ruleset DT5 
if e='e2' and s='d2' then result not specified in ruleset DT5 
```
2. Check for values tested but not set. The validator finds that:
```
Attribute s is tested for ='d2' but no value in this range is ever set by a rule
```
And if we look at the decision table (DT4) where s is set we can see its is set to either s1 or s2.

Most likely DT5 should be testing for 's2' though to be sure we need to review the original specifications just in case its DT4 that is in error.
Either way this is an issue that needs to be resolved.

