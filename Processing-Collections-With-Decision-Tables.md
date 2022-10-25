# Processing Collections With Decision Tables
In traditional programming languages you process the elements of a collection using some sort of looping construct.
In BizVR Decision Tables you don't need to construct loops.
Suppose you want to apply the rules in a decision table to every person in a collection named PERSONS. You just enter an expression like this 
`{p in PERSONS}`
This defines a context in which the decision table rules can be applied
Then each rule that references p will be applied to every p in the collection.
Example 1 every person
Example 2 every person over 65
Example 3 every person over 65 with different rules for males and females