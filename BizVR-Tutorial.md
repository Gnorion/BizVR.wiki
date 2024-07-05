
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
 
![image](https://github.com/Gnorion/BizVR/assets/116698180/f6a76502-5288-4862-b0b7-c4397bf7d0d2)

### 2. Enter your user id and password (or choose guest mode if you do not have one)
![image](https://github.com/Gnorion/BizVR/assets/116698180/4eb0b4ab-dff8-4649-99ee-c51edbf5cf8c)

Once logged in you should see something similar to this. 
 
![image](https://github.com/Gnorion/BizVR/assets/116698180/cd246072-efab-4de6-86b6-19a59b5a796c)


* The default partition will be DECISION TABLE SAMPLES
* The folder named “Reference Examples” is a Workspace with some examples you can look at. 
* Inside workspaces you can create projects.
* Inside projects you can create decisions. 
* Inside decisions you can create decision tables and ontology definitions. 
* Inside tables you can create individual rules
* Rules will consist of conditions and actions

### 3. Select DECISION TABLE SAMPLES in the left column  and then click on **Space** to create a new Workspace
  
![image](https://github.com/Gnorion/BizVR/assets/116698180/b275f0b0-6877-46a5-b37c-29325c404e9d)

### 4. Give your workspace a name. 
This workspace belongs to your user account. No one else can see the content of your workspace.
 
![image](https://github.com/Gnorion/BizVR/assets/116698180/f9a707ac-2188-451a-9fd5-54bd35a6e7d9)

### 6. It will show up like this
If you need to change any of the details, select the workspace and then click on the Space option at the top.

![image](https://github.com/Gnorion/BizVR/assets/116698180/23de41d7-b271-49e4-88fb-606659a04f1e)

### 7. Select it and click **Project**

![image](https://github.com/Gnorion/BizVR/assets/116698180/9bf05131-0306-4204-a632-a6c8b3ece857)

### 8. Name the project and save it

![image](https://github.com/Gnorion/BizVR/assets/116698180/44428c83-c5c0-476c-a89f-4b886b49f03b)

### 9 It will show up like this

![image](https://github.com/Gnorion/BizVR/assets/116698180/9419722e-6124-43d4-975d-9ae5d565ce08)


### 10. Select the project and click **Decision**
Fill out the fields and click **Create**

![image](https://github.com/Gnorion/BizVR/assets/116698180/60f8eef2-861d-43dc-be46-e4874c35695e)

Notice the items for Properties/Inputs/Outputs/Documentation and also the option to import models from external sources such as Excel and DMN. We’ll come back to that later.

Click Create. Now your screen should look like this:

![image](https://github.com/Gnorion/BizVR/assets/116698180/7d64ae3b-74ff-400d-b262-ae951dc5c913)

### 11 Click on Table to create a decision table

![image](https://github.com/Gnorion/BizVR/assets/116698180/2e658c07-dc39-4bd4-a769-4f081fcc4b3f)

The diagram will look lik this

![image](https://github.com/Gnorion/BizVR/assets/116698180/5f43350d-dfe3-4e01-b58b-2a488dffc4a0)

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
You can see the reference example here

![image](https://github.com/Gnorion/BizVR/assets/116698180/02ce7022-9fbf-4e23-aec0-e6d9459318fe)

![image](https://github.com/Gnorion/BizVR/assets/116698180/338c06f0-73c7-4eaf-9334-6327692b291f)

Congratulations!

* [[Tutorial Reference Example]]

Next step - Update the decision properties with formal input and output declarations 

* [[Tutorial Defining The Decision Properties]]     You need to set the inputs and outputs before you can use the validator
* [[Tutorial - Using The Validation Tool]]        
* [[Tutorial How to test a decision model]]         <<<< BEING REVISED, NOT CURRENTLY AVAILABLE, BUT STILL WORTH READING
* [[Tutorial Testing with a collection of inputs]]
* [[Tutorial Automating test data generation]]
* [[Tutorial Automating the checking of results]]
* [[Tutorial - Creating Decision Table Functions]]
* [[Tutorial How to test a decision model]]
* [[Tutorial - Creating Decision Table Functions]]

* [[Importing models from external sources]]

* [[Automatic Generation of Test Cases in JSON Format Using Validator]]  
* [Some alternative ways to structure the decision](https://github.com/Gnorion/BizVR/wiki/Decision-Data-Structural-Levels-(RGB))
