* [[Tutorial - Creating Decision Table Functions]]
* [[Tutorial - Using The Validation Tool]]
# BizVR Basic Tutorial - How to create your first decision model and decision table
This tutorial covers the basic mechanics of creating a decision model using the BizVR Decision Modeler

Other tutorials cover the methodologies that can be applied to decision modeling

## Business Problem 
Suppose your business needs to determine the price of toys using their color, size and shape. 
Let’s assume these are the business rules
* R1: small, red toys cost $5
* R2: large, square toys cost $10 
* R3: green, oval toys cost $15

## Modeling the Decision in a Formal Editor
Let’s also assume that we want to automate these rules so they can be applied automatically when someone visits our web page and puts items in their cart.
For this tutorial we will use the **BizVR Decision Modeler** (there are many other modeling tools available)

### 1. Click on this URL http://gnorion.com:3202/main and you should see this screen:
 
![image](https://github.com/Gnorion/BizVR/assets/116698180/88139b43-f91b-4024-b15d-950e18d7aff4)

### 2. Enter your user id and password (or choose guest mode if you do not have one)
Once logged in you should see something similar to this:
 
![image](https://github.com/Gnorion/BizVR/assets/116698180/86601ea3-ff07-45e0-b8c2-fea81507b517)

* On the left you will see a list of Partitions
* The orange folder named “BizVR Examples” is a Workspace. 
* Inside workspaces you can create Projects.
* Inside projects you can create Decisions. 
* Inside decisions you can create Decision Tables and Ontology Definitions. 
* Inside decision tables you can create Rules.
* Rules will consist of Conditions and Actions.

If you prefer to create your own workspace see [Creating Workspaces](https://github.com/Gnorion/BizVR/wiki/_new#_Creating_Workspaces)

TIP: If at any time things don’t seem to be working, logoff and back on again to refresh the workspace.

### 3. Select BizVR Examples Partition in the left column
  
![image](https://github.com/Gnorion/BizVR/assets/116698180/e55dc525-bbc5-499f-bb4a-45b512d0c7ec)

### 4. Then click + to create a new Workspace
 
![image](https://github.com/Gnorion/BizVR/assets/116698180/9ed37222-6169-4ef8-97a6-ba912603d8a5)

### 5. Give your workspace a unique name (other fields don't work yet). 
 
![image](https://github.com/Gnorion/BizVR/assets/116698180/80bf1676-4d9e-4e93-897f-18a347813a19)

### 6. Click the little cloud symbol to save your workspace (be careful not to click the trash can or you will delete it) 

![image](https://github.com/Gnorion/BizVR/assets/116698180/e27259dd-c233-45d8-bcca-e47f81c2a439)

### 7. Your workspace should show up in the list

![image](https://github.com/Gnorion/BizVR/assets/116698180/cf22b1e2-413e-4354-9fe4-67d2e91cad01)

### 8. Now click + to create a project in your workspace, name it and save it.

![image](https://github.com/Gnorion/BizVR/assets/116698180/32d3b71b-258a-46b7-b9e3-7d30dad4daf8)

### 8. It will show up like this

![image](https://github.com/Gnorion/BizVR/assets/116698180/ab6c4fc9-108d-47d3-a2f4-1eca1e5ca3ae)

### 10. Click to open the project

![image](https://github.com/Gnorion/BizVR/assets/116698180/1b713338-073c-4f07-84d8-3617b43da737)

### 9. Click + to create a decision, name it and save it

![image](https://github.com/Gnorion/BizVR/assets/116698180/64d33c3e-7e87-4736-acd6-7995b27c204a)

Notice the extra tab for Inputs/Outputs. Well come back to that later.

### 10. Now click on the decision to open it.

![image](https://github.com/Gnorion/BizVR/assets/116698180/911c24cc-47c7-483a-9ff2-3600f71bc77e)

The empty decision will look like this

![image](https://github.com/Gnorion/BizVR/assets/116698180/b14888a8-b804-4ebe-ba54-4c042a638a4b)

this symbol will go back one level 

![image](https://github.com/Gnorion/BizVR/assets/116698180/3e60a954-fde1-4746-ada6-011c51a96bde)

this symbol will create a decision table inside your decision 

![image](https://github.com/Gnorion/BizVR/assets/116698180/de6c28e7-5cb1-4c5b-9bb5-34d6255f8d05)

this symbol will generate a JSON export file containing your decision 

![image](https://github.com/Gnorion/BizVR/assets/116698180/cff19044-8c9a-4d3f-a1ec-ab8a1a04a94e)

11. Click the + to create a new decision table and name it

![image](https://github.com/Gnorion/BizVR/assets/116698180/05c76006-e86e-471c-be9a-739aadd43b64)
 
Save it using 

![image](https://github.com/Gnorion/BizVR/assets/116698180/1a960c68-6e2b-4d7d-aec5-9d9a01bcccfa)

Now your screen should look like this:

![image](https://github.com/Gnorion/BizVR/assets/116698180/25558d75-e57c-43a4-8571-b5791dd9e3d5)

### 12. Now click on this decision table to enter its details (you can also add more empty decision tables and give them names)
Initially you will see this screen 

![image](https://github.com/Gnorion/BizVR/assets/116698180/422c4223-2f5d-4475-91c5-8bb10ee6e6c9)

look for this symbol which allows you to add rows to the table

![image](https://github.com/Gnorion/BizVR/assets/116698180/336be7af-9c9f-4a28-9caa-aff85905089b)

### 13. Click to get into edit mode

![image](https://github.com/Gnorion/BizVR/assets/116698180/b3c87970-2299-41f1-bb44-af6f546262cf)

### 14 use the up/down arrows to add two more rows in the top part of the table (the condition section) 
and then toggle the cell options back to the condensed view

![image](https://github.com/Gnorion/BizVR/assets/116698180/e9104679-1a11-4248-83cf-cf0fdde9621d)

### 15. Now enter color, size and shape as the three conditions and price as the single action and save the decision table

![image](https://github.com/Gnorion/BizVR/assets/116698180/7df30657-61a9-4e7e-8c3c-d0c4f5f6f15b)

### 16. Now click the + symbol three times to add three rule columns

![image](https://github.com/Gnorion/BizVR/assets/116698180/e50863c4-c165-4e83-9f5d-ab00bdebf9ab)

### 17. Now complete the table by filling in the rules

![image](https://github.com/Gnorion/BizVR/assets/116698180/e3fc17f0-a9e9-40f6-b8c8-53f11db04494)

### 18. Don't forget to save it
### 19. Return to the decision diagram
Use this button 
![image](https://github.com/Gnorion/BizVR/assets/116698180/7223184e-099d-4eb1-a65a-db056a803096)

**DO NOT USE THE BROWSER BACK BUTTON SINCE THAT WILL LOG YOU OFF**

### 20. You should see this

![image](https://github.com/Gnorion/BizVR/assets/116698180/853e9c88-6998-4e3b-96b6-27601b3febab)

### 21. Now try adding another decision table to implement this rule:
if price >25 then shipping is free

![image](https://github.com/Gnorion/BizVR/assets/116698180/e6faf1b5-dbf4-4dca-880e-3c6a9f68d7dd)

### 22. Save it and return to the decision diagram
Notice how the two tables are now connected (automatically). This is because the output of DT01 (price) is an input to DT02

![image](https://github.com/Gnorion/BizVR/assets/116698180/f60af757-303c-4687-b738-ad8e67656174)

### 23. Let's now return to the Inputs and Outputs
Go back to this screen

![image](https://github.com/Gnorion/BizVR/assets/75703354/50f423bb-a3a1-4e1b-8206-594e919f889b)

### 24. Click on this symbol to edit the decision meta data

![image](https://github.com/Gnorion/BizVR/assets/75703354/e72ddc39-cd51-4557-a89c-f50e0982266a)

### 25.and then select the Input/Output tab 
![image](https://github.com/Gnorion/BizVR/assets/75703354/4f194a7c-bb42-4001-8830-ffc98c081ffb)
                   
### 26. Click + to add inputs and outputs and enter the following
![image](https://github.com/Gnorion/BizVR/assets/75703354/971b9209-33d2-43a3-ab86-f5aed68e6550)

### 27. Save and return to the decision diagram
Now it should look like this

![image](https://github.com/Gnorion/BizVR/assets/75703354/38dc2e19-7887-4d4b-8f51-4568bfbfef69)

The inputs and outputs are defined, the decision logic is defined and the tables are connected.

Congratulations!

* [[How to test a decision model]]
* [[Tutorial - Creating Decision Table Functions]]
* [[Tutorial - Using The Validation Tool]]
