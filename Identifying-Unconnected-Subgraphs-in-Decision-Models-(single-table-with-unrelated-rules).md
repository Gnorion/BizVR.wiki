Suppose you have these rules:
```
if A in [0..100] and D < 500 then X is 1
if A in [200..300] and B > 0 and D > 500 then X is 2
if C = 'red' then Y is 'A'
if C = 'green' then Y is 'B'
if C = 'blue' and E = T then E is F
```
You could represent this logic as a single decision table as follows:

![image](https://github.com/user-attachments/assets/dad0b45e-6426-4961-97d8-0dbd3542de6a)

Does this have any issues?

Validation will report this
```
I013 INFO: Model has disconnected components.
Not all of the attributes in the model are connected. 
There are 2 subgraphs. 
Subgraph 1 C->E and E->E and C->Y 
Subgraph 2 D->X and A->X and B->X . 
Circular logic in rule R5
Check your logic to make sure this is what you want.
```
![image](https://github.com/user-attachments/assets/03366bde-d593-4843-a2f3-564fa5b5616f)


This means that the logic might be better represented as two separate tables like this:

![image](https://github.com/user-attachments/assets/f2e6db61-0848-4718-9c98-431208451f96)

![image](https://github.com/user-attachments/assets/3b0a2a4d-73f5-40b5-a9df-79de3e732e5e)

![image](https://github.com/user-attachments/assets/95c391ee-2173-4ce5-97c6-4fc3a6746d20)

## Missing Rules
In the single table (with unrelated rules) you will find there are 81 missing rules

However in the separate tables there are only 30 missing rules

## Missing Condition Values
```
"A: in (100..200), < 0, > 300",
"B: <= 0",
"D: = 500",
"C: = other",
"E: = F"
```