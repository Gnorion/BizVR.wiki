# Using OTHER in rules

This decision table does not handle all possible combinations of values:

![image](https://github.com/Gnorion/BizVR/assets/75703354/ea1e4538-f85b-48d6-a5ff-423a75035309)

How should we deal with this?
### Method 1 Add explicit rules for the missing combinations based on suggestions from the validation engine:
![image](https://github.com/Gnorion/BizVR/assets/75703354/84c8d91a-6125-4bfa-bcf4-75e429119200)

This method is a bit more work but has the advantage that you can be very specific about the reasons why group did not get assigned.

### Method 2 Use the keyword OTHER to represent anything missing:
![image](https://github.com/Gnorion/BizVR/assets/75703354/ebd8053a-2ec7-4a2d-8550-f23e5570ddef)

This method is convenient if you just need  more general explanations of why the group did not get assigned

### Method 3 Set a default value for group
![image](https://github.com/Gnorion/BizVR/assets/75703354/f9230bf2-05a1-4f86-99a5-dc07202874d4)

This is simplest, but the disadvantage of this approach is it gives no information about why the group was not assigned



