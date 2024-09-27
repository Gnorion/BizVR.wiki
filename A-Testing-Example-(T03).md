Suppose you have this business decision:

![image](https://github.com/user-attachments/assets/863b1dff-21bb-4cd9-8019-46f9a08c320e)

with the following business rules

![image](https://github.com/user-attachments/assets/c2f3a574-d23b-4bd4-849c-1a2a3279c901)

How should we go about testing it?

If you run the validator it will suggest these test cases (you can add more if you want)
```
"test cases": [
{"testid": 1,"decision": "T03","age": 19,"income": 74999},
{"testid": 2,"decision": "T03","age": 19,"income": 75000},
{"testid": 3,"decision": "T03","age": 17,"income": 74999},
{"testid": 4,"decision": "T03","age": 17,"income": 75000},
{"testid": 5,"decision": "T03","age": 66,"income": 74999},
{"testid": 6,"decision": "T03","age": 66,"income": 75000}
]
```
You can then run these though the decision and check the result.

In order to do that you will have to copy each test into the evaluator and run each of the six tests separately and then check that you got the correct result.  

This is not a problem with just six test cases, but suppose you had hundreds.

And don't forget you will need to rerun all of these tests every time you make a change to the rules.

So is there a way we can automate this?

Yes, of course

## Step 1 (option 1) Create an expression that builds the test cases 
You can copy the test cases from VV directly into the expression like this. Just add the expected results if you want to automate the checking.

Just remember that inside an expression you do not put the double quotes around the property names:

![image](https://github.com/user-attachments/assets/2d01da42-339d-49d1-9b33-73424623e12b)

then create an expression to extract a single test case from the list of test cases based on the id:

![image](https://github.com/user-attachments/assets/242ac8ef-7a59-4da1-9074-c0e74930941e)

Then (because the return values is a list):

![image](https://github.com/user-attachments/assets/29eab642-b1b5-4b1b-bc14-5838c41dcb7d)


## Step 1 (option 2) Create a table to set the test values
This only requires a single table (compare with two expressions and a table for the other method) but you will have to enter the value into the table.
With the other method you can just copy the json test cases directly into the expression
The test id is the condition and the actions set the various values of the variables used in the business rules

![image](https://github.com/user-attachments/assets/29f00a66-3f85-49c9-9134-34b46d34f08c)

Now, using either of these methods you can feed a selected test case to the business rules:

![image](https://github.com/user-attachments/assets/191a1409-6ff5-4167-912f-d628d708e690)

In order to execute every test case you just need something that can invoke the decision in a loop passing it the various test ids one at a time.
The calling program doesn't need to know what the test cases are - it just needs to know how many.

And it can find that out by initially invoking the decision and executing the expression named "get number of test cases"

![image](https://github.com/user-attachments/assets/d7d8647f-af38-4e17-bff8-bbf48c1cb564)

which will return the number of test cases that are available to be run:
e.g.

![image](https://github.com/user-attachments/assets/b65cdbb5-56e2-4d94-b86e-b7d813fa70c2)

## Step 2 Add Table to Compare Actual and Expected
Add a table like this to compare the actual results with the expected results.
In this example we are only checking the value of "eligible" but you can check as many as necessary 

![image](https://github.com/user-attachments/assets/63c36ff3-8517-4cea-a86d-2609f289698a)

## Step 3 Run the Test Cases
You can either manually run the test cases one at a time in the execution environment or use an external program to invoke the decision passing in the test case number or use the generic DMN Test Case Handler ([[Generic Test Case Handler Modeled in DMN]])

In this example we provide the test case number ("atest") that will drive the expression that selects a test case

![image](https://github.com/user-attachments/assets/4d387c45-ce18-44a4-a7c2-6e2bba33c33d)

To select test cases from the decision table you just specify the value of N

![image](https://github.com/user-attachments/assets/362b5178-bab4-47eb-88d1-f14e31022856)

And then another option is to ignore the built in test cases entirely and specify your own test case:

![image](https://github.com/user-attachments/assets/7d1e0402-272a-4a3a-ad11-802ea6b97e79)

NOTE: this input must be in json format - so the property names are in double quotes.
Also you don't need to supply the testid and decision since they are not used

When you do this you should disconnect the expression and table that supply internal test cases so only the values you supply as input are used

![image](https://github.com/user-attachments/assets/7554428a-5a54-49ad-a18a-410e57b679d1)


## Step 4 Review Results

If you run test cases manually then you will see results like this
 
![image](https://github.com/user-attachments/assets/74d3a5ee-d567-4a58-985c-5a3a927fddda)

When you invoke this decision from the generic test case handler then these results will be passed back to the handler where you can create some summary statistics.
