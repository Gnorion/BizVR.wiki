[11/16 1:30 PM] Mike Parish
COMPARING DECISION MODELS
VV now has the ability to compare two decisions. If the export file contains two decisions in the decisions array then it can compare them and produce results like this. However, since BizVR cannot yet export two decision in a single export file this feature only exists in my test environment. But eventually we can add it.

In principle you could send VV any number of decisions and it could figure out the differences.

![image](https://github.com/Gnorion/BizVR/assets/116698180/80468dc0-1245-4deb-8ba0-651de857e88f)

VV will also identify conflicts between the rules in the two decisions - as might occur with two versions of the same decision when a rule in one of them inadvertently gets changed.

**DEPENDENCIES BETWEEN MULTIPLE DECISIONS** (moved over from the Marek thread)
Also, VV is capable of accepting any number of decisions at once and it will perform its analysis on the entire collection of rules.
For example here's a diagram that shows the dependencies it found between the attributes used in six different decisions.
For any given attribute (shown as a blue circle) you can see all the decisions that use it.

![image](https://github.com/Gnorion/BizVR/assets/116698180/31eeea4e-f20c-457e-a36f-1520e17aa7fd)
