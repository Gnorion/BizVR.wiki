# Abstract Decision Tables
## The Business Problem
Suppose you want to create a decision table that can figure out assignments of resources to suitable tasks.

You also want it to be applicable to the following situations:

* assigning nurses to patients
* assigning seats to passengers
* assigning gates to planes
* assigning pilots to planes
* assigning Xs to Ys (where you don't yet know what X and Y are)

Is this possible given that all these different scenarios have very little in common except for the notion of matching up a task to a suitable resource?
## The BizVR Solution
The solution is to solve the matching problem with a decision table at the abstract level and allow the individual situations to supply their own specific rules.
Here's what an abstract decision might look like:

![image](https://user-images.githubusercontent.com/75703354/193932986-a552f4e3-9621-4b19-b910-3476c932f2d8.png)


The assignment decision table contains real rules but its conditions refer to abstract functions that have no implementation.
![image](https://user-images.githubusercontent.com/75703354/193933643-0fb9b22d-dca9-45c7-8ab1-0139599d6a5d.png)

The abstract function might look like this:

![image](https://user-images.githubusercontent.com/75703354/193933790-42d466ee-d079-48d0-b96d-7a8dcbcddd77.png)

Anyone wishing to use the abstract solution must supply their own implementation of those functions using rules that are specific to their particular situation.

