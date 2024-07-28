* [OWL Reasoner](https://github.com/Gnorion/BizOnt/wiki/OWL-Reasoner)
* [Prolog Examples](https://github.com/AionNext/BizCod/wiki/Prolog-Examples)
* [[RDF and dependency Graphs]]

# Defining Decision Tables for RDF Triple Processing
Suppose you have some data about relationships between family members:

![image](https://github.com/Gnorion/BizVR/assets/75703354/5e4269c7-87d2-4856-b731-bb9634c00832)

![image](https://github.com/Gnorion/BizVR/assets/75703354/9f42f133-1ce6-40e5-abe1-8c97b041f4a6)

And we want to implement some rules of the form:

**if X is a parent of Y and Y has a sibling Z then X is a parent of Z**

Which will deduce some new parent relationships (shown in red):

![image](https://github.com/Gnorion/BizVR/assets/75703354/ddfa35cf-5971-4002-b041-7ab301684508)


We could write a decision table like this (BizVR Examples\Ontologies)

![image](https://github.com/Gnorion/BizVR/assets/75703354/2dc6689d-08d9-4d01-acce-8bf246e41688)

Which will produce these results:

![image](https://github.com/Gnorion/BizVR/assets/75703354/282eab9f-d3a6-4493-97bd-9f90eba8cc18)

You can also express the conditions more concisely as follows:

![image](https://github.com/Gnorion/BizVR/assets/75703354/383f27b6-7f03-4cf1-88a9-20f553a7dff9)


And the action section can be written like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/31d0f4d3-4d19-4648-b795-3d60fa9f3312)

This approach can be useful sometimes as it reveals more detail on the overall decision diagram:

![image](https://github.com/Gnorion/BizVR/assets/75703354/af30c4bf-fc8a-4e8c-8ca1-80f1851c4805)

This is most useful when 
* the decision table contains a single rule, or
* the decision table contains multiple rules but the action is simply X (i.e. execute the expression in the left most column)





