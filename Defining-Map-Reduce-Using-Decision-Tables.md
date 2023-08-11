# Defining Map/Reduce Using Decision Tables

![image](https://github.com/Gnorion/BizVR/assets/75703354/08dfff50-72d6-46d9-af34-39cb32aad6a0)

During execution, a distinct map DT is executed (in parallel) for every value of the attribute region. (maybe obtained using SELECT DISTINCT REGION FROM DB)

As those processes terminate, their values are processed by the reduce DT (which in this case just adds them on to a cumulative grand total


