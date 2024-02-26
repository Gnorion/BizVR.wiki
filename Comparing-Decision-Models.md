# COMPARING DECISION MODELS
VV now has the ability to compare two decisions. If the export file contains two decisions in the decisions array then it can compare them and produce results like this. 

![image](https://github.com/Gnorion/BizVR/assets/116698180/89b66ef1-bfb0-43c6-a00e-b5f467cde7f5)

![image](https://github.com/Gnorion/BizVR/assets/116698180/10aaa58f-01e5-47a7-9a5e-2a71e26c5604)

![image](https://github.com/Gnorion/BizVR/assets/116698180/e3f24a5a-5622-4164-8159-a7ef8d7e9b25)

![image](https://github.com/Gnorion/BizVR/assets/116698180/22765962-b123-4433-b238-92acf5153c70)

![image](https://github.com/Gnorion/BizVR/assets/116698180/34392101-1ea2-439f-b63f-9758f920c66f)


VV will also identify conflicts between the rules in the two decisions - as might occur with two versions of the same decision when a rule in one of them inadvertently gets changed.

**DEPENDENCIES BETWEEN MULTIPLE DECISIONS** (moved over from the Marek thread)
Also, VV is capable of accepting any number of decisions at once and it will perform its analysis on the entire collection of rules.
For example here's a diagram that shows the dependencies it found between the attributes used in six different decisions.
For any given attribute (shown as a blue circle) you can see all the decisions that use it.

![image](https://github.com/Gnorion/BizVR/assets/116698180/31eeea4e-f20c-457e-a36f-1520e17aa7fd)
