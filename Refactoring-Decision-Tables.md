# Refactoring Decision Tables
Consider the following business rules
```
R1: if length < 10 then price is 1 
R2: if length >= 10 and width < 5 then price is 2
R3: if length >= 10 and width >= 5 then price is 3 
R4: if height < 5 then category is 'A' 
R5: if height >= 5 and density >= 1 then category is 'B'
R6: if height >= 5 and density < 1 then category is 'C' 
	
```
They can be represented as a single decision table:

![image](https://github.com/Gnorion/BizVR/assets/116698180/09d764e4-9bff-4fc0-8cdf-637aedd674a9)

But they can also be represented as two separate tables like this:

![image](https://github.com/Gnorion/BizVR/assets/116698180/cf6a8878-fbad-4e99-b297-a5da432d9d93)
![image](https://github.com/Gnorion/BizVR/assets/116698180/8c1fec83-f0e8-4d17-9665-0cff5b4f1576)



