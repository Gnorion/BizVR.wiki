# Automated Test Data Generation
Suppose you want to test this decision table
![image](https://github.com/Gnorion/BizVR/assets/75703354/6461d0e5-fbfd-4fc3-9643-8dab9bad4b11)

Let's suppose we want to test with color: red or green, size: large or small and shape: square or round 

Some simple math tells us there are 2 (colors) x 2 (sizes) x 2 (shape) = 8 possible combinations.

You could hand write all the possible combinations of the values of color, size and shape. In this example there aren't too many. 
But if there were more values this could get tedious.
Fortunately its possible to write a decision table to generate all of thee automatically

First you need to decide what values are important and describe them in some JSON eg:

`{"COLORS":["red","green"],"SIZES":["small","large"],"SHAPES":["square","round"]}`

Then you can create a decision table like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/9be5fd1d-aca7-41bb-abb9-c764a1ca04f3)

This will output all possible combinations of the input values. You can then copy and paste that JSON into the input of your pricing decision.
Obviously you cannot use this technique to generate expected results - someone on the business side has to know what answer they are expecting.

Although if the person developing the tests wrote their own version of the pricing rules you could use that to provide the "expected" results.
Then running the tests would flag any variation between the results produced by the two decision tables.
This would, at least, provide two independent checks on the correctness of the rules.

Of course, as we all know, often it is the specification for the rules that is the source of the errors and having two people develop rules from the same spec is not going to resolve that.


![image](https://github.com/Gnorion/BizVR/assets/75703354/d1d0ee4a-1df7-4553-be03-7c364aa0fc73)


