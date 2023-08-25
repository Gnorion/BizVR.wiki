# Tutorial   Creating Decision Table Functions

BizVR supports many [[Different Types of Decision Tables]]

This tutorial covers how create and execute decision tables as functions

Here is a simple example that allocates resources to tasks:
![image](https://github.com/Gnorion/BizVR/assets/75703354/35772e0d-d77d-43c0-b383-8dcd5f7d7a50)

You can see on the input side there are two inputs:
 
![image](https://github.com/Gnorion/BizVR/assets/75703354/529198fa-a086-4f80-ae6c-f1399d6e2c1d)

These will be json structures like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/715f68ca-54c9-4f0f-adf7-e06b6261c900)

On the output side you can see a function call:

![image](https://github.com/Gnorion/BizVR/assets/75703354/f45347b4-a5bb-43f4-95b9-9050ff168ba0)

The output will also be json and will look like this

![image](https://github.com/Gnorion/BizVR/assets/75703354/f4a9ed6d-4494-47d2-9262-7a45b0691a00)

In the middle is the decision table which implements the function **allocate(RESOURCES,TASKS)**

Its important that the order of the arguments is the same in each place (Inputs, Decision Table and Outputs)

The decision table detail looks like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/d963dc29-fa81-424d-9c4b-3fc12e08443a)

The first two line define the context of the decision table. In this case every resource and every task that is in the input json.
The decision table will automatically create every combination of resource and task and then test the three conditions in lines 3, 4 and 5.

* Line 3 makes sure the resource is available 
* Line 4 checks that the capability of the resource matches the requirement of the task. In a real-world decision this might be quite complicated)
* Line 5 checks the resource cost. Rule 1 tells what to do if the resource cost is under the maximum cost allowed for the task. Rule 2 tells what to do when it isn't

When a match is found, the actions:
1. Create a new assignment 
1. Set a suitable description
1. Add the resource to the assignment.
1. Add the task to the assignment.
1. Add the new assignment to a list of assignments
1. Return the list as the output

We could also have done this instead of line 3:

**{aResource in RESOURCES where aResource.available='yes'}** 

This is reminiscent of a SQL query

# Alternate Representation
![image](https://github.com/Gnorion/BizVR/assets/75703354/d8260891-93c3-4c43-b93b-9f909b4fa8f5)

Most likely there would be a separate function for checking that the resource capabilities meet the task requirements.

This allows you to reveal a little more detail on the high level decision diagram.

![image](https://github.com/Gnorion/BizVR/assets/75703354/1b347fe6-c313-433a-a9db-ef955dc8de80)


# NOTES
As soon as a resource is allocated it is marked as unavailable. This means we might not allocate the least expensive option.
An alternative approach is to let the rules allocate all suitable resources to all possible tasks in one decision table and then in a second decision table review the assignments and pick the cheapest option.

There's an example of that here: [[Transportation Scheduling Execution Example]]

The decision tables are shown here [[Case Study Transportation Scheduling Approach 4 Pure Functions]]