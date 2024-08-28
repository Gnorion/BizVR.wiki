The purpose of the validator is to check a set of rules for logical inconsistencies.
To do this you send validator a json file containing the rules you want validated.
Rules are grouped into tables and tables are grouped into decisions. Decisions may also be grouped into projects.
The json file structure reflects this:
* A project is one or more decision
* A decision is one or more ruleset (table)
* A table is one or more rule

You have some options when sending rules to the validator:
## 1. Send One Entire decision
* The json file will contain a single decision in the decisions array.
* All its tables (rulesets) will be in the rulesets array 
* Any declared inputs will be listed in the decision inputs array. For DMN these will be the ovals on the diagram.
* Any declared outputs will be listed in the outputs array. DMN does not specify outputs.
* Test cases will be generated for the entire decision using the inputs specified

## 2. Send One table 
* The json file will contain a single decision in the decisions array.
* But now the ruleset array will contain only one table
* The decision inputs array will contain all of the conditions listed in the table
* The decision outputs array will contain all the actions listed in the table
* Test cases will be generated for the single table only using the inputs specified

Normally you would perform validation on individual tables (as you create them) and once all the tables are created you would perform validation on the entire decision and all its tables

However there are some additional options that you can use

## 3. Send Multiple Decisions 
Because the json file has an array for decisions you can send it more than one decision at the same time.
* Each of these decisions can be a single table or a complete set of tables for a decision or any arbitrary set of tables
* Each decision in the decisions array needs to follows the requirements listed above in #1 or #2
* Each of these separate decisions would need its own separate inputs array listing the relevant inputs to that particular decision.
* Test cases will be generated based on the inputs specified

For a DMN model you could divide up the tables into separate decisions and send them to validator as separate entries in the decisions array. 

When you send multiple decisions to the validator it will apply all of its analysis rules to the entire set of rules.

This means that if there are conflicts across decisions these will be detected.

Example
Suppose you have this decision model

![image](https://github.com/user-attachments/assets/e0172028-4038-4770-b302-286c09c77d92)

![image](https://github.com/user-attachments/assets/4fe41ce7-cb65-45e2-b81b-69780e1c9d12)


when you view the entire decision diagram you can validate the entire model - all the tables are sent the the validator as a single decision

When you view an individual table such as this 

![image](https://github.com/user-attachments/assets/206ef7b0-6167-470b-8ef3-0f6719efcf03)

You can validate just that table.

But its also possible to validate parts of the model.

### Validate Table 1 and Table 2
For example you might decide to validate just the tables in the red box

![image](https://github.com/user-attachments/assets/ff348958-c97a-4fa7-8a8f-16e43b85e490)

In this case you would send a single decision (in the decisions array) and only those two tables would be included in the ruleset array.

The decision inputs in this case would be A, B and T1 (the result that would come from table 3 if it were present).

Test cases will be generated far the variables A, B and T1

### Validate Table 2 and Table 3
Alternatively you might choose to validate this portion of the decision:

![image](https://github.com/user-attachments/assets/8e289404-20c0-4434-a604-de4420ea1442)

In this case the json decisions array will contain one decision that has the two tables T2 and T3 and the inputs array will contain B and C.

Test cases will be generated for variables B and C

### Validate Table 1+Table 2 and Table 3 as two separate decisions
Finally you might decide to validate two decisions at the same time.

In this case the json file would contain TWO decisions in the decisions array.

The first would be for Table 1+Table 2 and the second would just be for Table 3

![image](https://github.com/user-attachments/assets/3c4af2ed-1f6c-427e-bdd1-ef428220e15f)

While this is technically possible its better to do two separate validations for the decision of interest rather than a single combined validation.

VV will show the dependencies as 
![image](https://github.com/user-attachments/assets/8a73c8c7-6d53-4785-b6be-c8c85bb428c0)

### Validate Table 1 and Table 3 (omitting Table 2)

![image](https://github.com/user-attachments/assets/c05dbda2-4235-48f4-a501-586fede54680)

T1 and T3 can be sent to the validator as two separate decisions or as one. Either way the validator will detect that T1 and T3 and are not connected (because T2 is missing)

![image](https://github.com/user-attachments/assets/7bb43430-6758-4fc9-be19-d4d33370fdb3)


Also note that the tables you send to the validator do not need to be part of the same model - you can send any set of tables that come from any models anywhere. VV will still analyze them. If there are conflicts, VV will tell you. If the tables have nothing in common VV will tell you that too.


### Validate Table 1, Table2 and Table 3 as three separate Decisions

![image](https://github.com/user-attachments/assets/e0128dd7-382f-4003-9315-c6c754df760f)

Each table can be sent to the validator (in a single json file)  as three separate decisions by making three entries in the decisions array (one for each table). Validation will proceed as normal.
However the connection graph will look like this (because as separate decisions, some extra inputs are required)

![image](https://github.com/user-attachments/assets/ab7dd83b-8ba4-4a85-a7f6-37b85ad758ef)

And because now we have include all the table, everything in the diagram connects

The high level structure of the json would be as follows:

Each decision in the decisions[] array now contains only one table (though you can have as many as you want)

![image](https://github.com/user-attachments/assets/e9654f9f-d2f8-4282-9c59-9ff47fb76cbf)

![image](https://github.com/user-attachments/assets/5ac7e521-3a7b-430e-a3ba-ca6dd4a9a223)

## Generating Test Cases for multiple Decisions
Also when you send in separate decisions in the decisions[] array you will get back test cases separated by decision.
For example for the model with T2  and T3 which has two separate decisions in the array you get separate test cases for each.

![image](https://github.com/user-attachments/assets/f8360c5b-4d91-48a3-bbbf-17500c71ff6b)

You can see the inputs are different for each decision - but since the tables only have a single rule there's not much test data generated.

Similarly when you pass in three separate decisions (T1 and T2 and T3)you get back separate test cases for each decision:

![image](https://github.com/user-attachments/assets/0b8043e9-4b5c-4b6f-bfa8-e424c13c967d)

and if you add an extra rule to table 1 (T1 and T2 and T3 with more rules) then you will get more test cases
```
Table 1: R1: if T2 = 'yes' and A > 0 then output is 'yes'    
Table 1: R2: if T2 = 'no' and A < 0 then output is 'no'    
Table 2: R1: if T1 = 'yes' and B > 0 then T2 is 'yes'    
Table 3: R1: if C > 0 then T1 is 'yes'  
```

```
{
    "J31 testcases": {
        "tab": "TEST CASES",
        "title": "J31 Test Cases",
        "summary": "6 test cases generated",
        "test cases": [
            {
                "testid": "T1",
                "decision": "Table 3 decision",
                "C": 1
            },
            {
                "testid": "T2",
                "decision": "table 1 decision",
                "T2": "yes",
                "A": 1
            },
            {
                "testid": "T3",
                "decision": "table 1 decision",
                "T2": "yes",
                "A": -1
            },
            {
                "testid": "T4",
                "decision": "table 1 decision",
                "T2": "no",
                "A": 1
            },
            {
                "testid": "T5",
                "decision": "table 1 decision",
                "T2": "no",
                "A": -1
            },
            {
                "testid": "T6",
                "decision": "Table 2 decision",
                "T1": "yes",
                "B": 1
            }
        ]
    }
}
```