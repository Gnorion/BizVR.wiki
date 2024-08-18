Imagine you have a decision like this:

![image](https://github.com/user-attachments/assets/69fbbada-8e54-4ebf-aeb7-598f778e6408)

It would be impossible to test the entire set of 31 tables in one go.
The values tested for each variable declared as an input are
```
I1: = 1, in [10..50], in [50..100], in (100..500), in [500..1000], > 1000
I10: < 0, in [0..50], in [50..100], in (100..10000], in (1000..10000], > 10000
I11: = 'i11', = 'i11a', = 'i11b'
I2: = 'i2', = 'i2a', = '12b'
I3: = 'i3', = 'i3a', = 'i3b
I12: = 'i12', = 'i12a', = 'i12b
```
So in order to test every combination you would need 6x6x3x3x3x3 = 2916 tests (and the model is nowhere near finished)

A more effective way to proceed is to test each table separately.

A simple table such as this only requires 2 tests

![image](https://github.com/user-attachments/assets/aa6215df-28df-40dc-90da-b8abdda09e69)

But a more complex table like this one requires 75 test cases

![image](https://github.com/user-attachments/assets/9fd6ac48-eee4-4ffe-ab9a-66a2c192b1de)

In order to keep track of where I am during testing (since we don't yet have a built in mechanism) I am modifying the table name to show status information

![image](https://github.com/user-attachments/assets/d234724f-ba3f-42f5-8801-cc7e4d4b3a79)

For this table this means the table is Complete and Consistent and has 75 possible test cases

![image](https://github.com/user-attachments/assets/03b7a414-7453-4716-a114-2ba743fb85db)

At some point we should provide this annotation automatically.
And maybe its even possible to use an annotation like **T=38/75** to mean that 38 out of 75 tests have been run successfully (matched the expected results)



For the decision as a whole, the number of test cases will now be the SUM of the test cases for each table