# String Similarity Checking
Suppose you have this decision:

![image](https://github.com/Gnorion/BizVR/assets/116698180/61194815-8b44-4ada-9d4c-8793fe9642e2)

Notice that (technically) none of the declared inputs are actually used in any rule because the user has made simple typos in the names.

The validator can help you identify these. You will see a warning message like this

![image](https://github.com/Gnorion/BizVR/assets/116698180/0f69ff34-dd4f-40e3-821c-bba0aed918cd)


When it doesn't find an exact match for an input variable, it will look for the closest matching one and describe it in the report so you can fix your rules.

![image](https://github.com/Gnorion/BizVR/assets/116698180/a38b630e-1e9b-41ad-824e-eb90d5c1d9f3)

You can configure the threshold above which VV considers two string to be misspellings of the same string by creating a table named "settings" and adding a setting as follows:

![image](https://github.com/Gnorion/BizVR/assets/116698180/5c999fdc-25a1-4211-94e3-35d1242f3938)

If you lowered the threshold then you might see other options

![image](https://github.com/Gnorion/BizVR/assets/116698180/cff61819-abf8-4e25-8c97-808002e98ab2)


A similar process operates for the declared output variables.

VV will also use this method when checking that values set in rules are actually tested in later rules.
