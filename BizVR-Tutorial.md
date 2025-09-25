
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


You can enter the inputs and outputs here


<img width="534" height="268" alt="image" src="https://github.com/user-attachments/assets/044846b2-93d9-405d-bbf9-64bdd851afe8" />


### 9 Select the component and click **add new table**, give it a name and click **create**


<img width="1010" height="179" alt="image" src="https://github.com/user-attachments/assets/28385992-1d5a-4993-85f7-8eb44f636d31" />


### 10. Now click on this decision table and add more condition rows
Add two more rows in the top (condition) section:


<img width="333" height="199" alt="image" src="https://github.com/user-attachments/assets/3bd5866e-5bd4-491b-bee7-5a706b22d11e" />


### 11. Now in the implementation column enter color, size and shape. 
These are the three conditions and price as the single action. These are names of variables and need to conform to the usual variable naming conventions. You can also enter a more natural language form in the description column. You can put anything here. Now save the decision table


<img width="591" height="165" alt="image" src="https://github.com/user-attachments/assets/a5398601-b8c1-473b-acc3-66e224dbbb1c" />


### 12. Now add two more rule columns by clicking on a rule column heading:

<img width="347" height="198" alt="image" src="https://github.com/user-attachments/assets/dbdfcfc6-cdc4-4ca7-9afb-f2938c1ccb62" />

<img width="669" height="173" alt="image" src="https://github.com/user-attachments/assets/f8606584-3f4c-4b56-aa70-71ae2feb9a96" />



### 13. Now complete the table by filling in the rules. Don't forget to save it


<img width="670" height="171" alt="image" src="https://github.com/user-attachments/assets/2f8c51fc-6775-46e1-9649-5826583941d1" />


### 14. Click on the Decision name to see the overall diagram of the decision. It will just have the one table and will display the inputs and outputs to that particular table. Currently they are the same as the inputs and outputs to the entire decision but as you add more tables you will see different inputs and outputs depending on what each table is doing


<img width="480" height="326" alt="image" src="https://github.com/user-attachments/assets/bce4c342-0bc1-4a1c-b210-3b56582bd6b9" />

### 15. At this point you can run the validator to see if there are any problems

<img width="395" height="54" alt="image" src="https://github.com/user-attachments/assets/1cb4b6d3-c0ce-4634-ac47-e05fbede8b18" />

### 16. The validator will identify some issues

In the completeness section it will tell you that you have no rules for values other than the one you explicitly listed.

<img width="199" height="75" alt="image" src="https://github.com/user-attachments/assets/3d44bdaf-7f60-4246-96a1-49b6a6078c4f" />

This may be ok if you know that no other values will be sent to the rules. But if other values might show up then its a good idea to add rules to deal with that situation (perhaps with an error message)

For example:

<img width="834" height="236" alt="image" src="https://github.com/user-attachments/assets/910259e9-a607-4583-889b-a844a552967b" />

If you rerun the validator you  will now see that all values are accounted for but there are still some combinations that are not covered:

<img width="663" height="64" alt="image" src="https://github.com/user-attachments/assets/d933e78d-6ae9-4305-8a69-1ac08d4d9333" />


Once you add new rules to cover these situations the completeness section of the validator report should be empty.


The final table might look like this

<img width="805" height="229" alt="image" src="https://github.com/user-attachments/assets/33adebd1-12ff-47fd-9988-7fbf5513be5c" />

But suppose instead of writing rule 5 like this:  
<img width="63" height="158" alt="image" src="https://github.com/user-attachments/assets/917da823-94c4-4ee3-918f-50bdb854c459" /> you had modeled it like this:  <img width="59" height="150" alt="image" src="https://github.com/user-attachments/assets/491591f3-8b31-45b8-ac8b-b8f0f950e438" />

 Would that cause a problem?

If the item was green, small and round what would the price be?

Should it be $15 according to rule 3 or $10 according to rule 5?

This is an inconsistency in the rules that we need to resolve.

When we run the validator it will identify this inconsistency:

<img width="578" height="172" alt="image" src="https://github.com/user-attachments/assets/4d53869a-530f-4d32-934e-d42c05c9c012" />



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
