# Resource Allocation Example
## The Problem
We wish to allocation resources to tasks based on availability, capability and cost.
The input will be a collection of RESOURCES and TASKS

## The Decision Model
![image](https://github.com/Gnorion/BizVR/assets/75703354/0ae28bc0-f00c-4d6b-b542-8e353b56a8bf)

## Decision Table Solution using Functions 

![image](https://github.com/Gnorion/BizVR/assets/75703354/f98e58af-caf7-4413-9efd-bc1f2c2ae994)

## Execution
{
"RESOURCES":[
{"name":"truck1","capability":"transport","cost":5,"available":"yes"},
{"name":"truck2","capability":"medical","cost":5,"available":"yes"},
{"name":"truck4","capability":"medical","cost":15,"available":"no"},
{"name":"truck5","capability":"medical","cost":5,"available":"no"}
],
"TASKS":[
{"name":"task1","requirement":"transport","max_cost":5},
{"name":"task2","requirement":"medical","max_cost":10}
]
}

