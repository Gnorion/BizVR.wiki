# Defining Access Control Using Decision Tables

![image](https://github.com/Gnorion/BizVR/assets/75703354/7892d45c-2a19-4b1e-ab8a-986cbbad8668)

## Defining Access To Assets

![image](https://github.com/Gnorion/BizVR/assets/75703354/503094b5-0f0b-4ddc-b5c8-829e084cf5d1)

## Defining Groups and Group Membership
![image](https://github.com/Gnorion/BizVR/assets/75703354/cf5efce7-969f-4827-804e-003ad88b7eda)



## Validation of the Access Control Rules
Suppose you wrote these rules:

![image](https://github.com/Gnorion/BizVR/assets/75703354/1116d054-c26d-48af-8d70-7a937d8f4322)

VV will detect the following problems:
```
Attribute marek is set to read by rule R2 and write by rule R3 
when 
table  ='Determine Eligibility' and 
partition = 'BizVR Examples'    and 
workspace = 'Customer Examples' and 
project = 'Dave Heckeroth USAA' and 
decision = 'Eligibility'
```



