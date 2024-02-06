# Defining Validator Settings as Decision Tables

Currently the rule author has no control over what the validator analyses and returns to BizVR.
There are a couple of ways we could provide this feature
Marek could create a special "settings" dialog box in BizVR that gets passed to VV along with the export file.
We could just create a standard decision (named "settings") that would contain the various setting values.
* Option 1 would require Marek to do some programming and continually update the options available
* Option 2 is the simplest and easiest to achieve. It doesn't require any changes to the current BizVR - the user just creates a special table like this (named "settings"). New options can be easily added - only VV needs to be updated to respond to entries made in the settings table

 Example:

![image](https://github.com/Gnorion/BizVR/assets/116698180/d2575645-b315-4add-91d2-9e84a159a071)

![image](https://github.com/Gnorion/BizVR/assets/116698180/2ffddab8-6d7a-46cb-9194-c8cb8443c7c3)

For example VV has four different ways that it can handle gaps in string values:

1. Assume string values are complete and don't add any other values
1. Use generic OTHER for missing values. Add "other" to cover any missing values
1. Use explicit NOT(values) for missing values. eg not('red','green','blue')
1. Determine gaps as explicit string ranges eg ['blue'..'green']

#2 is the current default
This would be one of the user configurable settings.
Another might be to set a limit on the number of missing rules or test cases that are generated