# Executing BizVR Decision Models in Test Mode
BizVR Decision Modeler allows you to test your rules.
Suppose you have this decision table:

![image](https://github.com/Gnorion/BizVR/assets/75703354/6461d0e5-fbfd-4fc3-9643-8dab9bad4b11)

On the decision level diagram you will see a button with nine dots

![image](https://github.com/Gnorion/BizVR/assets/75703354/266e2beb-996c-4bed-b558-e22b4ba672d7)

This will take you to the testing environment.

On this screen you can enter the JSON that represents your test data (incidentally you don't have to create that test data by hand - you can write another decision table that will automatically generate all combinations of the possible inputs - see [Automated Test Data Generation](https://github.com/Gnorion/BizVR/wiki/Automated-Test-Data-Generation)

![image](https://github.com/Gnorion/BizVR/assets/75703354/65ed7431-1238-41ee-a4ee-5293139ab687)

When you click the gear symbol the rules will be executed and the results will appear to the right.

![image](https://github.com/Gnorion/BizVR/assets/75703354/b4fe936c-a417-4d25-a04b-a716a2cdc626)

## How to check the results automatically
1. add a property to your input data for the expected result. for example

![image](https://github.com/Gnorion/BizVR/assets/75703354/08fe9003-fc00-491c-864c-09a503dd9f5f)

2. Add a rule to your decision table to compare the actual result with the expected result and if they agree mark the test as PASS.
When you run the rules you will see something like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/4b01c97e-fecf-49c6-a302-0ba7c8448093)

Something along these lines will work:

![image](https://github.com/Gnorion/BizVR/assets/75703354/6365bd14-374d-4ba8-b34c-dd29f6990354)

