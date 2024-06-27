# BizVR to DMN Predefined Values Mapping
PREDEFINED VALUES (IN DMN) / CONSTRAINTS IN BIZVR

Turns out that DMN has the concept of "predefined values" for a variable

![image](https://github.com/Gnorion/BizVR/assets/116698180/395bda4c-dc5c-4e9f-b1eb-2646f027a80d)

Its not quite the same as our constraints (ours are more powerful because our constraints are actually a special type of decision table)
But it means we could grab those values from DMN and convert to a BizVR decision table names "constraints on customer risk"
 
Ironically even though DMN allows you to set predefined values it doesn't check what you actually type in the rules!!
 
They are optional in DMN, but if you provide them then they show like this in the XML

![image](https://github.com/Gnorion/BizVR/assets/116698180/3dbdb993-37be-407a-a756-dcad392d4fdb)

DMN strings will be in double quotes - so we'd need to change to singles in our table.
 
The difference between DMN predefined values and our constraints is:
DMN predefined values are local to the individual table (if you use the same variable in several tables you have to repeat the values - and try to get them right)
BizVR constraints are global across all rules in all tables in the decision. (we could even make them global across all decisions in a project if we make the constraints a part of the Ontology definition.
 
So whenever DMN specifies predefined values we could create a constraints table which would take this form

![image](https://github.com/Gnorion/BizVR/assets/116698180/76e807d9-ad98-468e-b708-6d1b4a31420e)


Its not critical but I'll add it to the spreadsheet.