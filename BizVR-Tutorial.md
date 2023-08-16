# BizVR Tutorial
This tutorial covers the mechanics of creating a decision model using the BizVR Decision Modeler
Other tutorials cover the methodologies that can be applied to decision modeling
The tables shown in this tutorial intentionally contain common flaws. 
See if you can find them yourself. And then use the built in Validator to check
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
  
![image](https://github.com/Gnorion/BizVR/assets/116698180/85600ac5-97ac-4c54-af8d-08d335491605)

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




                    
