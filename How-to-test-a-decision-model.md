# How to test a decision model
Your decision currently looks like this:

![image](https://github.com/Gnorion/BizVR/assets/116698180/853e9c88-6998-4e3b-96b6-27601b3febab)

While this correctly captures the decision and its component decision table, it is not yet executable.

In order to make it executable there are a number of additional steps:

1. Define the decision table as a function with input and output arguments
2. Define the inputs
3. Define the output (as an invocation of the decision table function)

Here are the detailed steps

### 1. Click on the decision table and change its name to this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/ad31b501-27fa-4a7a-9caf-d6a9b45275e0)


Also make sure the values are in single quotes like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/2dfd288a-dfc2-4c03-a10a-764d092a4364)

With one more action line to return the result. **Make sure to save it**

### Now edit the inputs and outputs to look like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/e0d9165e-c7ee-47b0-861e-f6ce1beef72d)

[[How to edit inputs and outputs]]

Now it should look like this

![image](https://github.com/Gnorion/BizVR/assets/75703354/38dc2e19-7887-4d4b-8f51-4568bfbfef69)

The inputs and outputs are defined, the decision logic is defined and the tables are connected.