back to [[Tutorial   Creating Decision Table Functions]]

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

By providing an additional input (named method)we can control how the decision table performs the allocation. Either first-come-first-served or assign all possible:

![image](https://github.com/Gnorion/BizVR/assets/75703354/5b9ef9f3-87bc-4f2d-98bf-0669bf6779d6)

The input json would now look like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/4f38f404-a813-43f5-8a21-70946818c39c)

And now there will be a lot more (potential) assignments in the output:
![image](https://github.com/Gnorion/BizVR/assets/75703354/7ccc7940-8d75-4f8b-89ac-755e02532139)

You can see that task1 has only one possible resource but task2 has three possible resources. truck3 is not suitable for either task.

Its important to remember that if you refer to additional variables in the rules then need to be declared in the input box on the decision diagram. The validation engine will remind you with a message if you forget: 

![image](https://github.com/Gnorion/BizVR/assets/75703354/e3749bd1-060f-4d5b-b8ce-cb3254b7d883)

back to [[Tutorial   Creating Decision Table Functions]]


