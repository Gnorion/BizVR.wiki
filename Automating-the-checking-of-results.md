# Automating the checking of results

We can add rules to the decision table to check whether the price determined by the rules is what the business expected by adding a field to the input json that contains the expected result. For example

![image](https://github.com/Gnorion/BizVR/assets/75703354/8c455936-2c3b-443f-8f18-e151c5f6d8df)

Now when we run the test we can see which ones passed or failed:

![image](https://github.com/Gnorion/BizVR/assets/75703354/840aa8fb-2f6c-42a7-9857-e80f73bf73fe)

What do we need to add to the decision table to accomplish this?

Here is the updated decision table:

![image](https://github.com/Gnorion/BizVR/assets/75703354/93ad71eb-7aa4-4339-a0f4-6b5e6faa8835)

Rule 4 is the one that does the important work of checking the price against the expected price
![image](https://github.com/Gnorion/BizVR/assets/75703354/41a715c9-7424-419c-85a7-1cc0a9a7cf3f)

But notice that we have added some more actions:

![image](https://github.com/Gnorion/BizVR/assets/75703354/2be857d1-e4f8-42ad-b032-945cf920ee32)

We set the default status of each test to FAIL. Only if the expected matches the actual price will this be set to PASS.
We record the rule that was involved in making the decision
We also describe the reasoning in a bit more detail





