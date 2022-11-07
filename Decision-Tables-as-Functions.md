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

![image](https://user-images.githubusercontent.com/116698180/200406514-c2518dc4-54ae-4ce3-9c4c-23e9bf2fefbb.png)

![image](https://user-images.githubusercontent.com/116698180/200406635-ac2a9836-5372-4bbb-9c74-affb73dd33d2.png)

