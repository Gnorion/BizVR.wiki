# Automatic Generation of Test Cases in JSON Format Using Validator
In addition to checking the integrity of a decision model, Validator is also capable of generating test cases suitable for testing the model.

How is this done?
1. VV first determines all the values of the input variables that are tested in the rules
1. Then it generates every combination of these values
1. Finally it outputs the results formatted as JSON which is suitable to be input to the decision during execution.

Here is an example that uses string condition values (RGB01)

Here's an example that uses numeric condition values:
Suppose you have this decision table (VCT03B)
![image](https://github.com/Gnorion/BizVR/assets/116698180/d877a60a-efab-4faa-90d5-02fa582999b9)

How many test cases are required and what are they?

VV will determine that 40 test cases are require.

Here are the first few

![image](https://github.com/Gnorion/BizVR/assets/116698180/feb683f6-2371-44ee-be07-5148c9c141f3)

Although the conditions in the table look complicated, VV is able to greatly simplify them to the following:
```
"R1: if age in [0..30] and income in [0..1000] then group is 'A'    ",
"R2: if age in (40..50) or  in [60..80) and income in [5000..6000] then group is 'B'    ",
"R3: if age > 100 or  in [25..50] and income in [7000..8000] then group is 'C'    ",
"R4: if age in [80..90] or  in (-4..-2) and income > 10000 then group is 'D'    "
```
