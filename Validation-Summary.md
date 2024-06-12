# Validation Summary
Gives an overall summary of the state of the decision
![image](https://github.com/Gnorion/BizVR/assets/116698180/78f0b262-31ac-4076-b260-463cd4b0a5b6)

* Shows the version of validator that was executed along with a summary of the latest features
* Shows the decision name
* Shows the date and time that validation was performed

![image](https://github.com/Gnorion/BizVR/assets/116698180/a2eb57f7-d2f6-4f20-9a5e-07c0ad2e5167)
* Shows if the decision is potentially executable (i.e. contains no fundamental errors that would prevent execution)
* Shows if the decision is complete. If it is not complete then some combinations of input values may produce no results
* Shows the number of errors that are preventing execution
* Shows the number of warnings

![image](https://github.com/Gnorion/BizVR/assets/116698180/e2096693-2ae5-4cf3-8da2-1c188f4b2495)
* Shows the actual number of rules in the model
* Shows the number of rules that are missing from the model

![image](https://github.com/Gnorion/BizVR/assets/116698180/8a83a80d-97c6-4752-9b1d-b2769739580f)
* Shows the number of test cases that were generated. Test cases are only generated for declared inputs based on the values tested in the rules.
* Shows the number of declared decision inputs that were never referenced in any rule (possibly because of misspelling - VV will suggest possible matches)
* Shows number declared outputs that were never set by any rule
* Shows the number of redundant rules and gives details on how redundant rules may be merged
* Shows the number of gaps in values tested

