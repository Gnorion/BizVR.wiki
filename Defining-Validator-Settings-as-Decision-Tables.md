# Defining Validator Settings as Decision Tables

The rule author can control what the validator analyses and returns to BizVR by setting some parameters in a "setting" table.

The action entries contain the settings and values. The conditions are ignored. 

 Example:

![image](https://github.com/Gnorion/BizVR/assets/116698180/fa6fd231-644c-4b92-831c-f2b1777da6fe)

![image](https://github.com/Gnorion/BizVR/assets/116698180/72402763-a516-4cb5-a248-0a63fb761ce2)

For example VV has four different ways that it can handle gaps in string values:

1. Assume string values are complete and don't add any other values
1. Use generic OTHER for missing values. Add "other" to cover any missing values
1. Use explicit NOT(values) for missing values. eg not('red','green','blue')
1. Determine gaps as explicit string ranges eg ['blue'..'green']

#2 is the current default
This would be one of the user configurable settings.
Another might be to set a limit on the number of missing rules or test cases that are generated