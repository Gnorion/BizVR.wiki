# Decision Views
Real world decision tables can get very complex. 
The question is how to better manage the complexity of the enterprise decision model. Thus the notion of the Decision Model View. 

A View is like looking at the Decision Model through a filter, just as one may look at a complex database through the filter of a SQL View to focus on just the data that is of interest at a given time. 

# Example
Suppose we have this decision table;

![image](https://user-images.githubusercontent.com/75703354/193679381-c11072b3-f2d3-452d-8354-38105dcd0bf7.png)

We can create a number of different views of the table based on color.
## Views Based On Color
### When color is 'A'
Only size is relevant

![image](https://user-images.githubusercontent.com/75703354/193679865-8575734a-6b01-4cc3-8fec-fe6dba5e5e24.png)

Even though there were two rules in the original for 'A', one of them was redundant. Shape does not affect the outcome.

### When color is 'B'
These rules apply. Both size and shape are relevant.

![image](https://user-images.githubusercontent.com/75703354/193680585-61ad5660-7075-40c2-8a7f-093c1ac9b8bd.png)

### When color is 'C'
Only shape is relevant

![image](https://user-images.githubusercontent.com/75703354/193680856-b3065e0a-364c-4d2b-9a73-a6a836dbe78a.png)
## Views Based on Size
We could also create views based on size
### When size is 1
![image](https://user-images.githubusercontent.com/75703354/193682729-7bd0b3ee-aa71-46c1-886a-3891e5a09d7e.png)

### When size is 2
![image](https://user-images.githubusercontent.com/75703354/193683154-205bec9f-6b1e-4f48-b339-1fbba93ea539.png)

### When size is 3
![image](https://user-images.githubusercontent.com/75703354/193683547-4cb8174c-e161-41d9-9a5f-dbfce1433b9c.png)
## Views Based on Shape
We could also create views based on shape
### When shape is 'X'
![image](https://user-images.githubusercontent.com/75703354/193684219-cd8d6f93-2afa-4148-8f22-d527fe2edfc0.png)
### When shape is 'Y'
![image](https://user-images.githubusercontent.com/75703354/193684612-68c679ef-65ff-4a37-9f2b-1f9deb0d0be1.png)
## Views Based on Price
Finally we could choose to create views based on the output values on price
### When price is 'p'
![image](https://user-images.githubusercontent.com/75703354/193685001-94212f42-b1e5-4763-822b-a6b1641fc0b2.png)
### When price is 'q'
![image](https://user-images.githubusercontent.com/75703354/193685328-49a47cbf-ac02-43a4-85c1-e77ffadd2ebe.png)
### When price is 'r'
![image](https://user-images.githubusercontent.com/75703354/193685726-286c673b-b25f-4b0c-9c54-bec2edc2e57b.png)
