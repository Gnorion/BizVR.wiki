Determining the dependency between two tables is an issue in both DMN and in BVR

In DMN the user must manually draw dependency arrows. 
This means they may either omit arrows when there is a dependency or they may add arrows when there is no real dependency

In BVR the dependency arrows are drawn automatically. 
However this only works when an explicit variable name in the condition of one table matches an explicit variable name in an action of a table.
"explicit" = only the variable name is used by itself

So two tables like this

![image](https://github.com/user-attachments/assets/13e2df19-7b9c-452c-a342-11293abcc6a6)

the arrow can be drawn automatically because the explicit output of DT1 is the variable "eligible" and that is an explicit input to DT2

![image](https://github.com/user-attachments/assets/87dd7e9a-abda-4be9-b4f6-27a2b979ffc4)
![image](https://github.com/user-attachments/assets/bf2f4c3a-6824-40d5-b4fc-1793a89d9a40)


However, if the conditions or actions are expressions that have the variable names embedded such as this

![image](https://github.com/user-attachments/assets/bebe1a84-1c19-4037-93db-4df438ac1551)

![image](https://github.com/user-attachments/assets/f7c9598b-aafb-4f94-b850-bb13376372db)
![image](https://github.com/user-attachments/assets/e5746584-35c5-4762-8b86-627157877deb)

then the dependency is not discovered automatically