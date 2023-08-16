# Case Study TLP Insurance Basic Decision Model Using Functions

![image](https://github.com/Gnorion/BizVR/assets/75703354/79c4e507-c717-4037-bebd-0183b79f08c3)

## Coverage Table
![image](https://github.com/Gnorion/BizVR/assets/75703354/5181fb4b-853d-4642-b1c2-6e9d74c68e52)
## Properties Table
![image](https://github.com/Gnorion/BizVR/assets/75703354/e4b8affc-8993-48dd-8a88-90d5eb3c1af1)
## Customer Table
![image](https://github.com/Gnorion/BizVR/assets/75703354/14058f79-9e72-427a-8857-2589c0a0c3b5)


## Sample Execution
![image](https://github.com/Gnorion/BizVR/assets/75703354/66158dd8-946a-45c1-bad2-4af09ee63857)

Notice that no risk was assigned to the property - that usually indicates that there are some missing rules.
If we run the Validation engine it will tell us (among other thengs) that these rules are missing from the property risk table

* `if property.age>25 and property.construction='straw' and property.value=10000 then result not specified `
* **`if property.age=25 and property.construction='straw' and property.value<10000 then result not specified `**
* `if property.age=25 and property.construction='straw' and property.value=10000 then result not specified `
* `if property.age=25 and property.construction='bricks' and property.value<10000 then result not specified`
* `if property.age=25 and property.construction='bricks' and property.value=10000 then result not specified `

The highlighted rule is the one that would have dealt with property risk in our execution example.
Of course the VV engine does not know what the result should be - the rule author needs to determine that.



Next........[[TLP Insurance Using Credit Scoring Sub Decision]]