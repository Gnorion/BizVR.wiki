# Defining Test Data For The Transportation Scheduling Example

I envisage a person in the role of "Tester" who might set up an entire workspace with "Decisions" that generate test data. And again if we use our existing table structure to represent the data which can be exportec then we can probably add rules to VV to check the test data. In fact if VV also had an example of the decision that the data was intended for it could probably cross check the values against what is tested in the actual rules. But we'll get to all of this in time.

To generate this set of drivers:

![image](https://github.com/Gnorion/BizVR/assets/75703354/52169370-7393-47e6-b138-2fb1a8155d3d)

The table would look like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/2231e74a-45f6-4872-b5c5-0418dd6ce072)

Orders is a bit more complex since each order contains an embedded customer object so we'll need two tables, one for each:

Orders can be defined like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/1ce7debb-0960-49f2-8a9b-1ef3837dd775)

And then the customers can be attached to the orders like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/c5078849-39e4-4f55-87c4-fe5ad0882612)

We could also have done it the other way around if the orders were embedded within the customer object


