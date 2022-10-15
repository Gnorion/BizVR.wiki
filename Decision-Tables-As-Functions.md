# Decision Tables As Functions
Functions may be defined in decision table form as follows:

![image](https://user-images.githubusercontent.com/75703354/196007404-8369ce86-97d3-4c95-a91e-8ec765df2df0.png)

The following restrictions apply
* There MUST be a single return value (which can be a collection)
* The data type of the function is the data type of this return value.
* Input arguments should be formally declared.
* Other conditions tested that are not passed in should be documented

The arguments may be used as conditions on their own or may be combined into more complex expressions:

![image](https://user-images.githubusercontent.com/75703354/196008172-00b6fc9b-a110-4ee8-96e8-6c13824ee096.png)

Such a function may then be used in the condition (or action of another rule)

![image](https://user-images.githubusercontent.com/75703354/196008343-5eedb027-a785-4220-bd56-0363a83331e2.png)
