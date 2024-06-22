# Negation in Rules
We need to be able to handle expressions of the form:
```
not 'red'          (meaning any value other than 'red')
not('red','green') (meaning any value other than 'red' and 'green')
other              (meaning any value not covered by any other rule in the current ruleset (DT)
```
## Examples
![image](https://github.com/Gnorion/BizVR/assets/116698180/19b51f49-381c-4961-884d-d480fa4ad6bb)

![image](https://github.com/Gnorion/BizVR/assets/116698180/92931a7e-e2d3-4476-8ded-4414a75d8ca7)

![image](https://github.com/Gnorion/BizVR/assets/116698180/62828093-6ea3-48e2-8678-54da486f42ac)
