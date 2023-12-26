# Mini Case Study
## Specification
Suppose we are given these rules by the business:
1.	if color = 'red' and size = 'small' then price is 1
2.	if color = 'green' then price is 2
3.	if color = 'blue' and size = 'large' then price is 3
## Decision
![image](https://github.com/Gnorion/BizVR/assets/116698180/3ff81fe9-832d-48c1-a1f5-3e62392372a1)
## Decision Table
![image](https://github.com/Gnorion/BizVR/assets/116698180/af67409c-38e9-4aca-9ea9-dd36590befad)
## Analysis
### Summary
![image](https://github.com/Gnorion/BizVR/assets/116698180/f3a19bf9-7959-48fb-9d43-72c244e17ba2)
### Warnings
Attribute size is tested in a rule but is never set in a rule or declared as a decision input. How does it get its value?
### Add size as a decision input
![image](https://github.com/Gnorion/BizVR/assets/116698180/09c6809a-1f84-4a92-b2df-ef4b534b6f87)
### Missing Rules
            "summary" : "There are 7 missing rules",
            "gaps" : ["color is (=other)", "size is (=other)"],
             "rule" : "if color='red' and size='large' then result not specified"
             "rule" : "if color='red' and size=other then result not specified"
              "rule" : "if color='blue' and size='small' then result not specified"
              "rule" : "if color='blue' and size=other then result not specified"
              "rule" : "if color=other and size='small' then result not specified"
              "rule" : "if color=other and size='large' then result not specified"
              "rule" : "if color=other and size=other then result not specified"
### Update the Rules to Cover other
![image](https://github.com/Gnorion/BizVR/assets/116698180/979ad2c4-fcda-4e02-81b8-dab0cc6a8575)
### Analysis
Now there are only 2 missing rules
              "rule" : "if color='red' and size='large' then result not specified"
              "rule" : "if color='blue' and size='small' then result not specified"

### Add Rules to Cover these
![image](https://github.com/Gnorion/BizVR/assets/116698180/eee81cc9-e5ee-4908-9ae4-3e0a4045cecd)
So now the table looks like this
![image](https://github.com/Gnorion/BizVR/assets/116698180/9923ead4-9a86-482f-89e3-80f97c215d77)
### Analysis
Now there are no missing rules
![image](https://github.com/Gnorion/BizVR/assets/116698180/36932cbf-8a50-4030-844d-508cb6fe087d)

But what about rule conflicts?
"summary" : "ACTION CONFLICT - between R2 DT1 and R7 DT1",
"severity" : "warning",
 "explanation" : "price is set to 2 by R2 and 0 by R7 when color  ='green' and size  =other",

We can make rule 2 more specific since it really only applies to large and small things

![image](https://github.com/Gnorion/BizVR/assets/116698180/4d9b3f8c-5a91-4551-816a-e98c66b48c4e)

### Final Analysis
Now everything is good

![image](https://github.com/Gnorion/BizVR/assets/116698180/a0a5bb02-53e5-4bc9-aac1-8da902ded4b8)

### Test Data
The validator also suggested the following 12 test cases that should be run to prove the rules produce the expected results

![image](https://github.com/Gnorion/BizVR/assets/116698180/fc814a97-333a-43cb-9e15-d47930200954)





