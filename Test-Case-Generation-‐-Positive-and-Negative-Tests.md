## POSITIVE/NEGATIVE TEST CASES

Looks like we can do this.

Basically all the + test cases are generated from the values actually tested in the rules

And all the -ve test cases can be generated from all the gaps between the values tested in the rules (i.e. the values that are not tested)

Ideally if the rules are complete there will be no -ve test cases.

Example

For this table

![image](https://github.com/user-attachments/assets/c390052a-46c1-4e54-9bf6-a97c3d6e0bb8)

Here is the + test case (a sample value that is in the range)

![image](https://github.com/user-attachments/assets/41219485-4645-4621-b338-b31feab2a95b)

The - test cases would be one value below the range and one value above the range

![image](https://github.com/user-attachments/assets/ec1ade71-fe1e-41ec-8ec9-d7ba4c3a0d5a)

But there's also another category of test cases - the exceptions - where the values are unexpected (such as " " for a numeric field)

Still need to figure out what value (if any) make sense to test here



When the rules get a bit more complex it starts to look like this

![image](https://github.com/user-attachments/assets/ef03b891-93e6-4164-aa4b-06fe08880987)

+ test cases (one value for age x 2 values for income)

![image](https://github.com/user-attachments/assets/9a71a307-8420-45b5-a3f2-fed032df9487)

-test cases (2 missing values for age x one missing value for income 1000 exactly)



![image](https://github.com/user-attachments/assets/24ecbe10-6790-4212-bc02-aa5c4b4279ea)

If we merged the + and - test cases into a single set then we'd get 9 test cases. (3 values of age x 3 values of income).

So generating separate sets will reduce the number of test cases required but its no longer testing every possible combination.

User must decide what is important.

Also if the user decides additional values would be useful they can easily add them by creating a "seeding" table in the model that just tests the attribute against any value they think is important. Those values will automatically be included in the text case generation.

For example a table like this will add values 10 and 16 for variable "a" and values 5 and 15 for variable "b" in addition to whatever the business rules are testing.

![image](https://github.com/user-attachments/assets/6b877ee6-76f3-4867-87b8-f51ddf95a49e)

This technique can also be used when the rules don't actually have any literal values (such as the eHarmony or scheduling models) and are simply comparing values supplied in the input data. VV cannot generate test cases from the rules since there are no values. But it can use the seeding data to generate cases since that contains actual literal values.



## MORE THOUGHTS ON TEST CASES
There may be several options for the user to pick from when generating test cases:
no text cases
+ case only - generated from the actual values used in the rules
- cases only - generated from the gaps in the values used in the rules
+ and - cases combined - all combinations of every possible value (may be very large)
exception cases (user needs to specify the exception values to be considered)
Seeded values (user optionally provides extra values for testing
Pinned values (user narrows the choice of values for some attributes e.g only test cases where age=18)
we may need to experiment with this a bit to see what makes most sense