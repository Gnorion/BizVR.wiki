# Defining Validator Settings as Decision Tables

The rule author can control what the validator analyses and returns to BizVR by setting some parameters in a "settings" table.

The action entries contain the settings and values. The conditions are ignored. 

 Example:

![image](https://github.com/Gnorion/BizVR/assets/116698180/fa6fd231-644c-4b92-831c-f2b1777da6fe)

![image](https://github.com/Gnorion/BizVR/assets/116698180/72402763-a516-4cb5-a248-0a63fb761ce2)

## String Handling Method
For example VV has four different ways that it can handle gaps in string values:

1. Assume string values are complete and don't add any other values
1. Use generic OTHER for missing values. Add "other" to cover any missing values
1. Use explicit NOT(values) for missing values. eg not('red','green','blue')
1. Determine gaps as explicit string ranges eg ['blue'..'green']

#2 is the current default
This would be one of the user configurable settings.

## Missing Rules Limit
If you have a lot of conditions with a lot of gaps in the various ranges you may have a considerable number of missing rules.
Figuring out the missing rules is a time consuming process and so the Validator by default limits its search to 50 missing rules.
If you have more missing rules than this you have two options
1. Examine the list of gaps in your rules and add rules to cover those gaps. This will reduce the number of missing rules.
2. Increase the missing rules limit by adding an entry in the settings table. Try to eliminate gaps first.

## Test Cases Limit
Test case generation can be a time consuming process to since the validator will generate a test case for every possible combination of every value tested for every attribute that is specified as a decision input.
For example if you had 6 input variables and each variable was tested in the rules for 2 possible outcomes then the total number of test cases would be 2x2x2x2x2x2 = 64.
During the initial stages of testing when you just need a few sample test cases you can list this generation by adding a setting named "test cases limit".
Once your decision is complete, consistent and redundancy free you can increase this limit.

Generally however its better to test each decision table independently first before you try to test the entire decision.

Validator will generate test cases on a table by table basis if you specify which table in the settings. 

For example
![image](https://github.com/Gnorion/BizVR/assets/116698180/07d4bcad-f29b-4ac8-822f-f1fa88d2ca05)

## Similarity Threshold
When Validator encounters a variable that is declared as an input to the decision but is never used in the condition of any rule it will flag it as a problem.
The Validator will also scan the variable names looking for close matches to the name - often its just a simple misspelling that causes the problem.
Validator will report the possible matches that exceed the similarity threshold (default is 50% but you can use settings to change the value) 

## Compression

## Gap Method
Controls how the validator analyses gaps in variable values.
**Ruleset **- looks for gaps at the ruleset level
**Decision **- looks for gaps at the decision level

## Dependency Type
This setting controls the kind of dependency diagram created by the validator
You can choose from
* attribute
* rule
* ruleset

### Attribute Dependency Diagram
![image](https://github.com/Gnorion/BizVR/assets/116698180/88ba0383-4087-422a-9421-0e4b4086b776)

### Ruleset Dependency
![image](https://github.com/Gnorion/BizVR/assets/116698180/ecd5ff89-1539-4fbd-848b-fb250c735c06)

More complex example

![image](https://github.com/Gnorion/BizVR/assets/116698180/185976ec-12af-48bc-be0f-9bf4a5396aa4)

### Rule Dependency
![image](https://github.com/user-attachments/assets/1099b3e4-28fa-44c2-96ed-dde0277ccfa5)

### Project Dependency
![image](https://github.com/user-attachments/assets/f233ae49-aab0-451c-912e-73df5d5410e0)


