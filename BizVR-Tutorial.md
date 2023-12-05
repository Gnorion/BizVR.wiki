* [[Tutorial How to test a decision model]]
* [[Tutorial - Creating Decision Table Functions]]
* [[Tutorial - Using The Validation Tool]]
# BizVR Basic Tutorial - How to create your first decision model and decision table
This tutorial covers the basic mechanics of creating a decision model using the BizVR Decision Modeler. Other tutorials cover the methodologies that can be applied to decision modeling

## Business Problem 
Suppose your business needs to determine the price of toys using their color, size and shape. 
Let’s assume these are the business rules
* R1: small, red toys cost $5
* R2: large, square toys cost $10 
* R3: green, oval toys cost $15

## Modeling the Decision in a Formal Editor
Let’s also assume that we want to automate these rules so they can be applied automatically when someone visits our web page and puts items in their cart. For this tutorial we will use the **BizVR Decision Modeler** (there are many other modeling tools available)

### 1. Click on this URL http://gnorion.com:3202/main and you should see this screen:
 
![image](https://github.com/Gnorion/BizVR/assets/116698180/88139b43-f91b-4024-b15d-950e18d7aff4)

### 2. Enter your user id and password (or choose guest mode if you do not have one)
Once logged in you should see something similar to this. Your partition may be empty.
 
![image](https://github.com/Gnorion/BizVR/assets/116698180/6d8d6f1c-cedd-4851-9611-85ba443a1125)


* The default partition will be DECISION TABLE SAMPLES
* The folder named “Reference Examples” is a Workspace. 
* Inside workspaces you can create Projects.
* Inside projects you can create Decisions. 
* Inside decisions you can create Decision Tables and Ontology Definitions. 

### 3. Select DECISION TABLE SAMPLES in the left column  and then click on **Space** to create a new Workspace
  
![image](https://github.com/Gnorion/BizVR/assets/116698180/e815fc7c-0117-4cf1-a704-146004a0ac53)

### 4. Give your workspace a unique name (other fields don't work yet). 
 
![image](https://github.com/Gnorion/BizVR/assets/116698180/a7e47839-66d9-49a2-86d7-0c362e5f3efe)

### 5. Your workspace should show up in the list

![image](https://github.com/Gnorion/BizVR/assets/116698180/ed06fc51-4865-4d0c-9326-9ac6af13d2e3)

### 6. It will show up like this

![image](https://github.com/Gnorion/BizVR/assets/116698180/6ec652bc-8b73-4deb-be12-c0c0c82ef3c3)

### 7. Select it and click **Project**

![image](https://github.com/Gnorion/BizVR/assets/116698180/ae9a3569-1924-47f4-90df-a24ee2cc191a)

### 8. Name the project and save it

![image](https://github.com/Gnorion/BizVR/assets/116698180/456243c8-9b33-4722-b946-5bf198d882f6)

### 11. Select the project and click **Decision**
Fill out the fields and click **Create**

![image](https://github.com/Gnorion/BizVR/assets/116698180/76101024-bb30-41a7-afed-3a9c4572e4ed)

Notice the items for Properties/Inputs/Outputs/Documentation. We’ll come back to that later.

The empty decision will look like this

![image](https://github.com/Gnorion/BizVR/assets/75703354/470c22e8-2956-46c6-bc8b-2476aa181b13)

![image](https://github.com/Gnorion/BizVR/assets/116698180/3e60a954-fde1-4746-ada6-011c51a96bde) this symbol will go back one level. 
![image](https://github.com/Gnorion/BizVR/assets/116698180/de6c28e7-5cb1-4c5b-9bb5-34d6255f8d05) this symbol will create a decision table. 

### 11. Click the + to create a new decision table and name it

![image](https://github.com/Gnorion/BizVR/assets/116698180/05c76006-e86e-471c-be9a-739aadd43b64)
 
Save it using ![image](https://github.com/Gnorion/BizVR/assets/116698180/1a960c68-6e2b-4d7d-aec5-9d9a01bcccfa)

Now your screen should look like this:

![image](https://github.com/Gnorion/BizVR/assets/116698180/25558d75-e57c-43a4-8571-b5791dd9e3d5)

### 12. Now click on this decision table to enter its details (you can also add more empty decision tables and give them names)
Initially you will see this screen 

![image](https://github.com/Gnorion/BizVR/assets/116698180/422c4223-2f5d-4475-91c5-8bb10ee6e6c9)

look for this symbol which allows you to add rows to the table ![image](https://github.com/Gnorion/BizVR/assets/116698180/336be7af-9c9f-4a28-9caa-aff85905089b)

### 13. Click to get into edit mode

![image](https://github.com/Gnorion/BizVR/assets/116698180/b3c87970-2299-41f1-bb44-af6f546262cf)

### 14 use the up/down arrows to add two more rows in the top part of the table (the condition section) 
and then toggle the cell options back to the condensed view

![image](https://github.com/Gnorion/BizVR/assets/116698180/e9104679-1a11-4248-83cf-cf0fdde9621d)

### 15. Now enter color, size and shape as the three conditions and price as the single action and save the decision table

![image](https://github.com/Gnorion/BizVR/assets/116698180/7df30657-61a9-4e7e-8c3c-d0c4f5f6f15b)

### 16. Now click the + symbol three times to add three rule columns

![image](https://github.com/Gnorion/BizVR/assets/116698180/e50863c4-c165-4e83-9f5d-ab00bdebf9ab)

### 17. Now complete the table by filling in the rules. Don't forget to save it

![image](https://github.com/Gnorion/BizVR/assets/116698180/e3fc17f0-a9e9-40f6-b8c8-53f11db04494)

Exit to the decision diagram using this button:![image](https://github.com/Gnorion/BizVR/assets/116698180/7223184e-099d-4eb1-a65a-db056a803096)

**DO NOT USE THE BROWSER BACK BUTTON SINCE THAT WILL LOG YOU OFF**

### You should now see this

![image](https://github.com/Gnorion/BizVR/assets/116698180/853e9c88-6998-4e3b-96b6-27601b3febab)

Congratulations!

* [[Tutorial How to test a decision model]]  <<<< NEXT
* [[Tutorial Testing with a collection of inputs]]
* [[Tutorial Automating test data generation]]
* [[Tutorial Automating the checking of results]]

* [[Tutorial - Creating Decision Table Functions]]
* [[Tutorial - Using The Validation Tool]]
