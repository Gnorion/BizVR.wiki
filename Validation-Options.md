The purpose of the validator is to check a set of rules for logical inconsistencies.
To do this you send validator a json file containing the rules you want validated.
Rules are grouped into tables and tables are grouped into decisions. Decisions may also be grouped into projects.
The json file structure reflects this:
* A project is one or more decision
* A decision is one or more ruleset (table)
* A table is one or more rule

You have some options when sending rules to the validator:
## 1. Send an Entire decision
The json file will contain a single decision in the decisions array.
All its tables (rulesets) will be in the rulesets array 
Any declared inputs will be listed in the decision inputs array. For DMN these will be the ovals on the diagram.
Any declared outputs will be listed in the outputs array. DMN does not specify outputs.

## 2. Send a Single table 
The json file will contain a single decision in the decisions array.
But now the ruleset array will contain only one table
The decision inputs array will contain all of the conditions listed in the table
The decision outputs array will contain all the actions listed in the table

Normally you would perform validation on individual tables (as you create them) and once all the tables are created you would perform validation on the entire decision and all its tables

However there are some additional options that you can use

## Multiple decisions 
Because the json file has an array for decisions you can send it more than one decision at the same time.
Each of these decisions can be a single table or a complete set of tables for a decision or any arbitrary collection of tables
Each decision in the decisions array needs to follows the requirements listed above in #1 or #2

When you send multiple decisions to the validator it will apply all of its analysis rules to the entire set of rules.
This means that if there are conflicts across decisions these will be detected.
