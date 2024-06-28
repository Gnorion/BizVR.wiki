# Thoughts on DMN Expressions
In a DMN Diagram there is a distinction between a decision table box and an expression box.
Decision tables in DMN can set multiple outputs whereas expressions can only set a single output

For example:

![image](https://github.com/Gnorion/BizVR/assets/116698180/26f37cf8-26cd-48b3-a195-cfa0f5243213)

The decision table named "Determine Classification" uses rules to process average as an input and produces classification as an output

![image](https://github.com/Gnorion/BizVR/assets/116698180/cd20b51a-3bc4-4523-80c7-f228ee44228f)

The expression box named "Calculate Average Score" uses the expression language to calculate the average of a list of numbers

![image](https://github.com/Gnorion/BizVR/assets/116698180/9b396180-36d5-4af5-9a0f-3fcf9ba65fdc)

In this example the expression is very simple, but it could be a very complex multi line expression.

## How Does BizVR Deal With This
In BizVR there is no distinction. Both forms are modeled as decision tables.

A DMN expression box is essentially a decision table with one unconditional rule and one output variable.

So BizVR does not need to make a distinction between the two forms. Everything in BizVR is a decision table.

In BizVR you can put an expression into any cell in a decision table. 

If the expression is particularly long, or the result needs to be referenced in more than one place then you can create a separate decision table to set the value of an attribute and just use the attribute name in the decision table.