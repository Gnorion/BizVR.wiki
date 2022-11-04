# Resource Allocation Flat Data Model Standard Decision Tables (No functions, no methods)
The data model is very simple. There are no functions or methods. Everything is accomplished with attributes
All of the of the attributes necessary to specify any kind of resource are in a single class. 
This means there will, inevitably, be some redundancy.
For example equipment has a date of manufacture, but humans have a birth date but we need to store both
## Data Model
![image](https://user-images.githubusercontent.com/116698180/199596756-8d7421e8-fc63-471e-a4ac-b3795f54390e.png)
## Decision Model
The matching of resources to tasks is done very simply by comparing the resource capability with the task requirement.
The calculation of the cost is a bit more complex since it depends on what type of resource is being assigned (human, robot, equipment) and so there is a a separate table to determine that.
Calculation of the task duration only depends on whether its an easy or difficult task. There's a separate table for that.
Because the DT that allocates resources to tasks needs both the cost and the duration it will backward chain to determine those values before doing the matching.
![image](https://user-images.githubusercontent.com/116698180/199594333-6c3427ba-3027-4544-902b-5bcf0ec23f1e.png)

## Decision Tables
### Allocate Resources to Tasks
![image](https://user-images.githubusercontent.com/116698180/199599349-48c579af-c12c-4911-87bd-36c17ee877ab.png)
### Determine Cost
![image](https://user-images.githubusercontent.com/116698180/199599259-274e05be-1dc0-43c1-aa58-369d414d540a.png)
### Determine Duration
![image](https://user-images.githubusercontent.com/116698180/199599174-3a102aee-3ce0-46cb-9de9-0dd8a78a2c10.png)



[Alternative Approaches](https://github.com/Gnorion/BizVR/wiki/Resource-Allocation--Alternative-Approaches)