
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
 

<img width="454" height="412" alt="image" src="https://github.com/user-attachments/assets/a8712bf3-97ee-4c4b-b71a-a471b81e1905" />


### 2. Enter your user id and password 

Once logged in you should see something similar to this. 
 

<img width="873" height="509" alt="image" src="https://github.com/user-attachments/assets/3f77d561-d2bf-4cbf-b273-e4815b7d9386" />



* The default partition will be DECISION TABLE SAMPLES
* The folder named “Reference Examples” is a Workspace with some examples you can look at. 
* Inside workspaces you can create projects.
* Inside projects you can create decisions. 
* Inside decisions you can create decision tables and ontology definitions. 
* Inside tables you can create individual rules
* Rules will consist of conditions and actions

### 3. Click the **create new** button to create a new Workspace

### 4. Give your workspace a name. 
This workspace belongs to your user account. No one else can see the content of your workspace.
 

<img width="526" height="734" alt="image" src="https://github.com/user-attachments/assets/801ec7a5-7adc-4e40-ae65-b30e4110cb7e" />


### 6. It will show up like this


<img width="890" height="210" alt="image" src="https://github.com/user-attachments/assets/3dead0de-e55d-47ee-a8ea-1a114aeee221" />


### 7. Select it and click **create new project**. Give the project a name and click **create**


### 8. Select the project and click **create new component**, give it a name and click **create**


Notice that you can name the inputs and outputs for this component. You can update this later.


<img width="531" height="373" alt="image" src="https://github.com/user-attachments/assets/c62ee7e8-0c1c-4ed9-b46b-c1be7375a667" />


### 9 Select the component and click **add new table**, give it a name and click **create**


<img width="1010" height="179" alt="image" src="https://github.com/user-attachments/assets/28385992-1d5a-4993-85f7-8eb44f636d31" />


### 10. Now click on this decision table and add more condition rows
Add two more rows in the top (condition) section:


<img width="333" height="199" alt="image" src="https://github.com/user-attachments/assets/3bd5866e-5bd4-491b-bee7-5a706b22d11e" />


### 11. Now in the implementation column enter color, size and shape. 
These are the three conditions and price as the single action. These are names of variables and need to conform to the usual variable naming conventions. You can also enter a more natural language form in the description column. You can put anything here. Now save the decision table


<img width="591" height="165" alt="image" src="https://github.com/user-attachments/assets/a5398601-b8c1-473b-acc3-66e224dbbb1c" />


### 16. Now add two more rule columns by clicking on a rule column heading:

<img width="347" height="198" alt="image" src="https://github.com/user-attachments/assets/dbdfcfc6-cdc4-4ca7-9afb-f2938c1ccb62" />

<img width="669" height="173" alt="image" src="https://github.com/user-attachments/assets/f8606584-3f4c-4b56-aa70-71ae2feb9a96" />



### 17. Now complete the table by filling in the rules. Don't forget to save it


<img width="670" height="171" alt="image" src="https://github.com/user-attachments/assets/2f8c51fc-6775-46e1-9649-5826583941d1" />


### 18. Click on the Decision name to see the overall diagram of the decision. It will jusy have the one table:


<img width="480" height="326" alt="image" src="https://github.com/user-attachments/assets/bce4c342-0bc1-4a1c-b210-3b56582bd6b9" />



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
