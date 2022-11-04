# Resource Allocation Flat Data Model Using Functions and Methods

In this model there are still just three objects: Resources, Tasks and Assignments with similar attributes as before but the model is defined in terms of functions and methods instead of standard decision tables. There is no inferencing required. The main allocation function drives the entire decision.
## The Data Model
We can see in this data model that cost and duration are no longer attributes but instead are instance methods (defined using decision tables)

![image](https://user-images.githubusercontent.com/116698180/199603524-7f5caf06-a7d0-4966-8d70-7183ae26c901.png)

## The Decision Model
The main resource allocation logic is now defined as a function call using two arguments - the collection of Resources and the collection of Tasks. The output of this function is a collection of Assignments. 
* One of the advantages of this approach is that the cost and duration methods are only invoked when we find a matched pair of resources and tasks.
* But a disadvantage is that we may end up calling those methods more than once for each resource and task. 
![image](https://user-images.githubusercontent.com/116698180/199603472-453cca22-40f9-49bc-9c31-7ae1cca74f00.png)

## The Decision Tables
### The Allocate Function
![image](https://user-images.githubusercontent.com/116698180/199605003-87ec34eb-9ccc-45bc-8dbd-5ad8cf642219.png)

### The Cost Method for Resources
![image](https://user-images.githubusercontent.com/116698180/199605149-31f339dc-20be-4fc7-b25c-9318d1dd1c7b.png)

### The Duration Method for Tasks
![image](https://user-images.githubusercontent.com/116698180/199605261-f51959ce-e80f-4f2c-9125-4837bef4abdc.png)


[Alternative Approaches](https://github.com/Gnorion/BizVR/wiki/Resource-Allocation--Alternative-Approaches)

