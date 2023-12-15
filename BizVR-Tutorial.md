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

### 6. It will show up like this

![image](https://github.com/Gnorion/BizVR/assets/116698180/6ec652bc-8b73-4deb-be12-c0c0c82ef3c3)

### 7. Select it and click **Project**

![image](https://github.com/Gnorion/BizVR/assets/116698180/ae9a3569-1924-47f4-90df-a24ee2cc191a)

### 8. Name the project and save it

![image](https://github.com/Gnorion/BizVR/assets/116698180/456243c8-9b33-4722-b946-5bf198d882f6)

### 9 It will show up like this

![image](https://github.com/Gnorion/BizVR/assets/116698180/9371be10-6f30-4bdb-a709-973bf199b3bb)


### 10. Select the project and click **Decision**
Fill out the fields and click **Create**

![image](https://github.com/Gnorion/BizVR/assets/116698180/76101024-bb30-41a7-afed-3a9c4572e4ed)

Notice the items for Properties/Inputs/Outputs/Documentation. We’ll come back to that later.

Click Create. Now your screen should look like this:

![image](https://github.com/Gnorion/BizVR/assets/116698180/7cc5a032-4449-4486-a040-a7ca9afb4f1f)

### 11 Click on Table to create a decision table

![image](https://github.com/Gnorion/BizVR/assets/116698180/6467bfaa-c9df-41ec-92aa-25b280f81ec3)

The diagram will look lik this

![image](https://github.com/Gnorion/BizVR/assets/116698180/c2de8a8f-b7d4-418f-9fae-2ce71b0d39d7)

### 12. Now click on this decision table to enter its details (you can also add more empty decision tables and give them names)
Initially you will see this screen 

![image](https://github.com/Gnorion/BizVR/assets/116698180/512fad54-f2e9-4e2b-8325-d0498180af89)

look for this symbol which allows you to add rows to the table ![image](https://github.com/Gnorion/BizVR/assets/116698180/52b523c0-9e57-47da-9bef-12261c060b1e)

### 13. Click to get into edit mode

![image](https://github.com/Gnorion/BizVR/assets/116698180/dc313229-c864-4920-822f-53cb16b5317c)

### 14. Now enter color, size and shape as the three conditions and price as the single action and save the decision table

![image](https://github.com/Gnorion/BizVR/assets/116698180/7df30657-61a9-4e7e-8c3c-d0c4f5f6f15b)

### 16. Now click the ![image](https://github.com/Gnorion/BizVR/assets/116698180/5edb94f8-2916-4bc4-932d-05e4548cca75) symbol three times to add three rule columns

![image](https://github.com/Gnorion/BizVR/assets/116698180/e50863c4-c165-4e83-9f5d-ab00bdebf9ab)

### 17. Now complete the table by filling in the rules. Don't forget to save it

![image](https://github.com/Gnorion/BizVR/assets/116698180/e3fc17f0-a9e9-40f6-b8c8-53f11db04494)

Save to the decision diagram using this button:![image](https://github.com/Gnorion/BizVR/assets/116698180/ee5a6d29-a658-4483-b64a-d79aa604a95a)
Use this button to return to the main diagram 
![image](https://github.com/Gnorion/BizVR/assets/116698180/5304008d-99d1-4caa-b58b-9928cb3b68ba)

**DO NOT USE THE BROWSER BACK BUTTON SINCE THAT WILL LOG YOU OFF**

### You should now see this

![image](https://github.com/Gnorion/BizVR/assets/116698180/853e9c88-6998-4e3b-96b6-27601b3febab)

Congratulations!
Next step - Update the decision properties with input and out put definitions [[Tutorial Defining The Decision Properties]]

If you click this 
![image](https://github.com/Gnorion/BizVR/assets/116698180/fba96ea5-e5b3-4e99-95e4-37bb155127da)
 you can get feedback from the validator on any problems with the rules.

* [[Tutorial Defining The Decision Properties]] You need to set the inputs and outputs before you can use the validator
* [[Tutorial - Using The Validation Tool]] Currently its in json format but eventually the messages will appear with the objects they refer to
* [[Tutorial How to test a decision model]]  <<<< NEXT BUT MAREK IS REWORKING THIS SO ITS NOT CURRENTLY AVAILABLE BUT STILL WORTH READING
* [[Tutorial Testing with a collection of inputs]]
* [[Tutorial Automating test data generation]]
* [[Tutorial Automating the checking of results]]

* [[Tutorial - Creating Decision Table Functions]]

