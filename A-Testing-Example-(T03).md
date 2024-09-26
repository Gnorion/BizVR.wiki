Suppose you have this business decision:

![image](https://github.com/user-attachments/assets/863b1dff-21bb-4cd9-8019-46f9a08c320e)

with the following business rules

![image](https://github.com/user-attachments/assets/c2f3a574-d23b-4bd4-849c-1a2a3279c901)

How should we go about testing it?

If you run the validator it will suggest these test cases:
```
"test cases": [
{"testid": "Test1","decision": "T03","age": 19,"income": 74999},
{"testid": "Test2","decision": "T03","age": 19,"income": 75000},
{"testid": "Test3","decision": "T03","age": 17,"income": 74999},
{"testid": "Test4","decision": "T03","age": 17,"income": 75000},
{"testid": "Test5","decision": "T03","age": 66,"income": 74999},
{"testid": "Test6","decision": "T03","age": 66,"income": 75000}
]
```
You can then run these though the decision and check the result.

In order to do that you will have to copy each test into the evaluator and run each of the six tests separately and then check that you got the correct result.  

This is not a problem with just six test cases, but suppose you had hundreds.

And don't forget you will need to rerun all of these tests every time you make a change to the rules.

So is there a way we can automate this?