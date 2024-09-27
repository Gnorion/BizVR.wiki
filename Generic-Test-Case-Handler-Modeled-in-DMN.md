# The Problem
You have many decisions that need to be tested and each decision needs many test cases to be run and checked
# Possible Solutions
* Run each test case manually and then check the results
* Write some java code to execute the decisions and then check the results by hand
* Create a DMN model to run the test cases and check the results

We'll assume you don't want the first two options

# A DMN Solution
Its possible to create a DMN model that can handle the testing of many decisions:

![image](https://github.com/user-attachments/assets/11c26a67-30c4-4a7a-b488-c2fd71511120)

In order to use this framework you just need to add a few things to the model that is to be tested:

![image](https://github.com/user-attachments/assets/8b660766-81f0-4cc1-b35e-9aabc18bfc04)

![image](https://github.com/user-attachments/assets/2a7fc38f-3825-4649-9593-da43ead03217)


[[Example of a (self) Testable Decision Model]](https://github.com/Gnorion/BizVR/wiki/A-Testing-Example-(T03))
