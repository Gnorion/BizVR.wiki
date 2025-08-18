# Defining Abstract Decision Tables
* Abstract decision tables can be designed to solve certain kinds of problems at a very generic level.
* It does this by making use of function calls that have no implementation (in the abstract model)
* In order to use an abstract decision the user will need to supply implementations of those functions as decision tables.
* This is similar to the concept of Interfaces in programming languages

In this scheduling example, the table matches resources to tasks based on the rules contained in the function canPerform.
In the abstract decision there is no implementation of this function.

To use this abstract decision the user will:

1. Create his own business entities as subclasses of Resources and Task (using the inheritance mechanism)

![image](https://github.com/Gnorion/BizVR/assets/75703354/0d2abb28-94b0-42f0-9a10-fb1c053641cc)

2. Create his own problems specific definition of the canPerform function

The abstract table might look like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/c207d748-4cba-42a0-b937-176707945dbc)

And the user would need to write their specific rules in a table like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/cee3955f-9fd8-4cab-99ef-0675ec005894)


