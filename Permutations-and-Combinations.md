# Permutations and Combinations

`{x,y,z in [1..4] where distinct, x<y, y<z}`
Generates these combinations 
123, 124, 234, 134

`{x,y,z in [1..3] where distinct}`
Generates permutations of 3 out of 3
123,132,213,231,312,321

And without the ‘distinct’ you’d get all 27 permutations: 111, 112, 113,...333

We can also define functions to compute the values of nCr and nPr as follows:
### FUNCTION:combinations(n,r)->number
![image](https://user-images.githubusercontent.com/116698180/199814393-de65ac85-1483-4d40-bc91-6f5bb06acead.png)
### FUNCTION:permutations(n,r)->number
![image](https://user-images.githubusercontent.com/116698180/199814825-6ad32c71-96a7-41ce-929b-8eb99cebcef1.png)


The total number of permutations allowing for repetition would simply be n^r


### Robustness
Since these functions are only defined for certain values of n and r we can make the function more robust as follows:
![image](https://user-images.githubusercontent.com/116698180/199816305-634f6d25-6573-402e-9525-c0aabae08777.png)

We could also add meaningful text messages to describe the errors more precisely

### FUNCTION: factorial(n)
The factorial function might be defined like this (recursively)
![image](https://user-images.githubusercontent.com/116698180/199817137-a1d35bfb-c255-4448-b9c1-2a1ba686bd01.png)
