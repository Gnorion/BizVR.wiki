# Decision Tables As Functions
Functions may be defined in decision table form as follows:

![image](https://user-images.githubusercontent.com/116698180/200405989-475889ce-3677-4328-9d26-cae70318288e.png)

The following restrictions apply
* There MUST be a single return value (which can be a collection)
* The data type of the function is the data type of this return value.
* Input arguments should be formally declared.
* Other conditions tested that are not passed in should be documented

The arguments may be used as conditions on their own or may be combined into more complex expressions:
### Example 1
![image](https://user-images.githubusercontent.com/116698180/200404943-d58c0ca8-a2a6-4fff-a716-cc220a2bc080.png)

Such a function may then be used in the condition (or action of another rule)

![image](https://user-images.githubusercontent.com/116698180/200405200-004a58b0-e3ed-4b1b-85ac-24521c66d517.png)
### Example 2

![image](https://user-images.githubusercontent.com/75703354/196058604-9e71c358-320c-4cf3-a11d-1a915f008fa0.png)

![image](https://user-images.githubusercontent.com/75703354/196058635-5a0747e2-b835-41c7-93b5-750a04c3b46b.png)

