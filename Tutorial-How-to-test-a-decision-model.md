# Tutorial How to test a decision model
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

![image](https://github.com/Gnorion/BizVR/assets/75703354/0f7b249f-da4f-437b-9db3-5f87c54c0b01)

And modify the action line to return the result. **Make sure to save it**

### Now edit the inputs and outputs to look like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/e6ff588f-e962-4414-bd84-6194d83cc29d)

### 2. To do this, exit to this screen

![image](https://github.com/Gnorion/BizVR/assets/75703354/50f423bb-a3a1-4e1b-8206-594e919f889b)

### 3. Click on this symbol to edit the decision meta data

![image](https://github.com/Gnorion/BizVR/assets/75703354/e72ddc39-cd51-4557-a89c-f50e0982266a)

### 4.and then select the Input/Output tab 
![image](https://github.com/Gnorion/BizVR/assets/75703354/4f194a7c-bb42-4001-8830-ffc98c081ffb)
                   
### 4. Click + to add inputs and outputs and enter the following
![image](https://github.com/Gnorion/BizVR/assets/75703354/bad55ece-d95a-4f4a-a2b7-f0acd9680c3f)

### 5. Save and return to the decision diagram

![image](https://github.com/Gnorion/BizVR/assets/75703354/45d5349c-01e2-43fd-a5a1-a1452cbce32d)

Click on the symbol with nine dots (execution)

You will see this screen:

![image](https://github.com/Gnorion/BizVR/assets/75703354/ab0b44ea-8597-4175-b4bd-aaf30dac68eb)

#### Enter the following json for your input values (or just copy/paste).

**{**
 **"color":"red","size":"small","shape":"square"**
**}**

![image](https://github.com/Gnorion/BizVR/assets/75703354/3d9a84ae-bc3a-424d-ada4-30f44435e56b)

And then click the little gear symbol to execute the rules.

You should see this (if you don't, carefully check the spelling and punctuation) :

![image](https://github.com/Gnorion/BizVR/assets/75703354/92096002-4ded-43a8-9f21-1c97e305daba)

[[Tutorial Testing with a collection of inputs]]
