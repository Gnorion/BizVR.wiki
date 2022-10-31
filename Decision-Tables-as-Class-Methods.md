# Decision Tables as Class Methods
Example

To define the method "new" which creates an instance of a class using positional parameters:

![image](https://user-images.githubusercontent.com/75703354/197569970-ac8690b2-f1fa-4a82-9a66-eadb97976734.png)

This can be invoked in the action of another decision tables as follows:

![image](https://user-images.githubusercontent.com/75703354/197570783-9a42f0a1-4e2a-429e-a25b-76f63ea09c09.png)

This is similar to how a programmer might define the "new" method.

However, in BizVR there is a much simpler way to do this. You don't need to create a special method to do it. You can use the built in method. Then you only need to write this:
![image](https://user-images.githubusercontent.com/75703354/197571735-d824fbf8-4eda-46d9-89d7-872a5e4b47b8.png)

By specifying keywords for the values you want to set you can populate any or all of the attributes of the class. 

If you define your own method then it has to have positional arguments for everything you want to set.

NOTE: parentheses are always required for method calls even if there are no arguments passed in. eg PERSON.new() would create an instance of PERSON but with none of its properties set.