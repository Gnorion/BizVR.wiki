# Decision Data Structural Levels (RGB)
## Level 1 No Inherent Structure
The data exists as a number of separate fields that have no inherent relationship to each other except that they are all used within a single decision
Example

![image](https://github.com/Gnorion/BizVR/assets/116698180/911cb92c-831c-4d4c-b45d-c935c319dc96)

The input to this decision, in json format, might look like this:
```
{"policy": "T1",
 "peril": "wolf",
 "bankruptcies": 2,
 "years_at_current_address": 5,
 "years_in_business": 5,
 "value": 100001
}
```
And the output mightlook like this:
```
{"overall_risk":"high"}
```

However, if we think about it a bit more we may conclude that the various attributes can be grouped according to the thing they describe.
For example