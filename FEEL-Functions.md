Functions
FEEL has function literals (or anonymous functions) that you can use to create functions. The DMN specification currently does not provide an explicit way of declaring a variable as a function, but BizVR allows a function to be defined as a decision table

Example:

function(a, b) a + b
In this example, the FEEL expression creates a function that adds the parameters a and b and returns the result.

In BizVR it can be defined as a decision table

![image](https://github.com/Gnorion/BizVR/assets/116698180/2f7f1f05-a4d6-4813-be86-6ed888c52e16)

Or if you want to include error checking:

![image](https://github.com/Gnorion/BizVR/assets/116698180/a093a35c-9b17-4c17-852f-ce678a70d4eb)

