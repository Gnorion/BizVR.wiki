# Defining Decision Trees Using Decision Tables
Suppose you want to model this decision tree:

![image](https://github.com/Gnorion/BizVR/assets/75703354/44ee0604-7314-4e1c-a0e7-8d0de101cbf4)

You could do it with a single decision table but the tree structure is not obvious and every attribute needs to be included even though they are not used by most of the rules.

![image](https://github.com/Gnorion/BizVR/assets/75703354/b35ecf1c-daf9-4cff-b6ba-750c9428cfe5)

![image](https://github.com/Gnorion/BizVR/assets/75703354/43add893-785a-41ae-b7b1-f98092187e72)

Or you could do it with a set of tables like this where the tree structure is much clearer

![image](https://github.com/Gnorion/BizVR/assets/75703354/2a167c9a-2fcc-4533-82a6-f98477e12cef)

Each table in this tree structure is much simpler and only uses the relevant conditions

![image](https://github.com/Gnorion/BizVR/assets/75703354/8cb35a01-eef8-421e-b149-02eb965a3f4f)

Also the disadvantage of using a single tree  is that in can introduce spurious missing rules.
Notice that in the rules we have tested for < and > but the = test is missing.
This will result in some missing rules.

* For the single table we find there are (apparently) 162 missing rules (because the single table needs to consider all combinations - even if they don't apply). This may then make it harder to find the 4 missing rules that are real (see below)
* For the tree structured tables we find there are only 4 missing rules (one for each place where we forgot the = test)


