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

Yes, of course

## Step 1 (option 1) Create an expression that builds the test cases 
You can copy the test cases from VV directly into the expression like this

Just remember that inside an expression you do not put the double quotes around the property names:

![image](https://github.com/user-attachments/assets/f9a0b79d-fbad-4dbc-83d0-c7e36e97e834)

then create an expression to extract a single test case from the list of test cases based on the id:

![image](https://github.com/user-attachments/assets/242ac8ef-7a59-4da1-9074-c0e74930941e)

Then (because the return values is a list):

![image](https://github.com/user-attachments/assets/29eab642-b1b5-4b1b-bc14-5838c41dcb7d)


## Step 1 (option 2) Create a table to set the test values
This only requires a single table (compare with two expressions and a table for the other method) but you will have to enter the value into the table.
With the other method you can just copy the json test cases directly into the expression
The test id is the condition and the actions set the various values of the variables used in the business rules

![image](https://github.com/user-attachments/assets/29f00a66-3f85-49c9-9134-34b46d34f08c)


