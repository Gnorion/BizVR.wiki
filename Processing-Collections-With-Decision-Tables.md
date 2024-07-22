# Processing Collections With Decision Tables
* In traditional programming languages you process the elements of a collection using some sort of looping construct.
* In BizVR Decision Tables you don't need to construct loops.
* Suppose you want to apply the rules in a decision table to every person in a collection named PERSONS. You just enter an expression like this 
 `{p in PERSONS}`
* This defines a context in which the decision table rules can be applied
* Then each rule that references p will be applied to every p in the collection.
* Example 0 The DT sees just one instance of person and no looping occurs

![image](https://user-images.githubusercontent.com/75703354/197918258-3952cdfe-a6a8-40c1-a885-41873a68accc.png)

* Example 1 The DT sees every person in the collection of PERSONS

![image](https://user-images.githubusercontent.com/75703354/197915973-b5a11706-497d-4dd3-b2f7-344d0bb20e96.png)

* Example 2 The DT only sees those PERSONS with age < 21 (if there are any). It does nothing with persons >=21. Though we could create a separate DT to handle that case.

![image](https://user-images.githubusercontent.com/75703354/197916773-8dec525e-8255-4062-bf54-0495503c6d10.png)

* Example 3 The DT sees two different subsets of PERSONS and has rules for dealing with both. This requires that BOTH subsets be non-empty

![image](https://user-images.githubusercontent.com/75703354/197917764-151bd797-ee87-44bd-9304-9421c67bfb8b.png)

* Example 4 The DT sees two subsets either of which could be empty

![image](https://user-images.githubusercontent.com/75703354/197919472-72cf0411-dcc1-4d83-ac09-b57d66b70155.png)



* Example 2 every person over 65
* Example 3 every person over 65 with different rules for males and females

What about multiple collections