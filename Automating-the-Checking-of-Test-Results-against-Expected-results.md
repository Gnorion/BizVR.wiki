Here is a way you might use BVR decisions to define the checking of test results against expected results for any decision

This example uses the TLP example but the method is the same for all decisions:

![image](https://github.com/user-attachments/assets/1bc0fd90-b1a4-4c24-ac37-2d2019c07a57)

The changes collection that is input is created by the deep-diff js function which can compare ANY two json files. 
When you execute a test of the TLP decision BizVR will automatically find the differences between the actual results and expected results (assuming you have set up some expected results). 

As part of setting up a test case you will specify the decision that is to be used to check the results. Its a good idea to define this decision in the same project as the decision its checking.

If you do not specify a decision of your own then BVR will just use the generic deep-diff utility

These "raw" differences are then fed to your test result comparison decision to determine if the differences are significant. You decide what is a significant difference.


[[How to Compare json Results using js and deep-diff]]
It consists of a collection of changes (or differences).

The structure of the changes object is this
```
[{"change":{
     "type": "E",                             // can be E, D or N
     "path": "results -> overall_risk",       // json property affected - in the case of TLP its overall_risk
     "lhs": "medium",                         // expected value of overall_risk (medium)
     "rhs": "high"                            // actual value of overall_risk (high)
         }
}]
```  

So instead of trying to write rules that compare all of the fields that might be in the actual and expected json (which would be different for every decision that creates them) we write rules about the generic object change which always has the same four fields.
The only thing we need to do in our decision table is set the path to the specific json property that we we want to compare between the actual and expected.
Here's what a decision might look like that reviews the actual and expected results from the TLP example.

## Defining Custom Rules to Compare Actual and Expected Results

In this table rule R1 just counts the number of times the property "overall_risk" is different between the actual and expected
If there are no differences at all then R2 sets total changes to zero.
R3 counts the number if changes that resulted in a new property in the actual that was not in the expected.
R4 counts the properties that were expected but not found in the actual
![image](https://github.com/user-attachments/assets/a837509c-0226-410d-a314-2665686e61af)

Once we have these counts (and we can count anything that's important to us) we can use the second table to check the counts
![image](https://github.com/user-attachments/assets/b70bedab-8c20-4b16-b3c0-af5647bf3922)
R1 gives a FAIL if there are more than 10 differences (of any kind)
R2 suggested a REVIEW when there are 10 or fewer differences and the number of tye E differences is less than 5
and so on

You can write any rules that you want to check the actual against the expected

## What This Looks Like In Your Workspace
So in your TLP project space you might have this:

![image](https://github.com/user-attachments/assets/5c9480ba-65a6-4236-aa4e-25e850c9f34d)

One decision is your business rules like this

![image](https://github.com/user-attachments/assets/aa0db326-0b04-45dd-90e4-07e2623712b4)

And the other is the rules that you will use to compare actual and expected results during testing (illustrated above)

