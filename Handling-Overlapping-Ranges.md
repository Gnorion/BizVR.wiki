# Handling Overlapping Ranges
Suppose we have a table like this where the conditions for age overlap in the region [50..60].
Its not actually a conflict since the values for gender serve to distinguish the cases.

![image](https://github.com/user-attachments/assets/c8f0cf76-0b13-4f6f-a958-0ba7741db1a5)

### How Does VV determine Missing rules
1. determine any missing values for the conditions
1. compute the set of all possible combinations of all the attributes and conditions used in the ruleset
1. eliminate from the set any combinations that are covered by the specified rules


### Currently VV will produce this result
It constructs missing rules from the other conditions of each attribute in the table.
Unfortunately when there are overlapping ranges this results in a partially correct assessment.
```
if age<60 and gender='male' then result not specified in ruleset DT1
if age>50 and gender='female' then result not specified in ruleset DT1
```
### Preferred result
```
if age<=50 and gender='male' then result not specified in ruleset DT1
if age>=60 and gender='female' then result not specified in ruleset DT1
```

### Why does this occur?
It occurs because there is an overlap between >50 and <60

### How do we resolve it?
#### 1. Put the rules in separate tables
![image](https://github.com/user-attachments/assets/922cc0bf-0ed5-4fdf-94d2-46de611adfad)
![image](https://github.com/user-attachments/assets/2a41d52d-023d-4b55-b754-d4eb94656d4f)
````
if age>=60 and gender='female' then result not specified in ruleset DT1
if age<=50 and gender='male' then result not specified in ruleset DT2
````
#### 2. Model as non-overlapping ranges

This has the advantage of making it clearer that there is an area of overlap in age which is distinguished by means of gender

![image](https://github.com/user-attachments/assets/32720068-a3d5-4224-bcc5-0decbaf75fe1)
```
if age<=50 and gender='male' then result not specified in ruleset DT1
if age>=60 and gender='female' then result not specified in ruleset DT1
```

#### 3. Figure out a way for VV to handle this automatically
VV will first identify any gaps in the conditions age>50 and age<60 - because they overlap there are no gaps
Currently VV generates all combinations of age (>50 and <60) and gender (male,female) = 4
Then it will eliminate the conditions already covered leaving the incorrect conclusion.

VV needs to take some additional action when there is overlap in the conditions.

It first needs to create a set of non-overlapping ranges

So <60, >50 will become <=50, (50..60), >=60 (which is what we have in #2 above which was done manually)


CASES

No|Original Conditions|Non Overlapping equivalent
-|-|-
1| >50, <60 | <=50, (50..60), >=60
2|>=50, <=60 | <50, [50..60], >60
3| >50, [60..70] | <=50, (50..60), [60..70]
4| [50..70],[60..80] | [50..60), [60..70], (70..80]


### Extending to more than two conditions
![image](https://github.com/user-attachments/assets/273f86c0-89b0-4955-b844-33393ac866f9)

No|Original Conditions|Non Overlapping equivalent
-|-|-
1|<0, [10..20],<10  | <10, [10..20], >20
2|[10..20],[15..25]|<10,[10..15),[15..25],>25
3|<0, [10..20],<10, [15..25] | <0, [0..10), [10..15), [15..25],>25
4|<= 60,> 50,[40..51],(30..80)|<= 30,	[31..39],	[40..50],	[52..60],	[61..79],	>= 80
5|<= 60,> 50,[40..50],(30..80)|<= 30,	[31..39],	[40..50],	[51..60],	[61..79]	>= 80
6|<= 60	> 50,[40..49],(30..80)|<= 30,	[40..49],	[51..60],	[61..79],	>= 80,	{[31..39], 50}

