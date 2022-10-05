# Visualizing the Execution of Decision Models

Suppose we have this decision model

![image](https://user-images.githubusercontent.com/75703354/193916231-efc3ff0c-febd-434a-a248-8e7579b369ad.png)

During execution (in the BizVR environment) we could visualize the progress by coloring the tables

![image](https://user-images.githubusercontent.com/75703354/193915912-b47c8009-2926-43d8-8b4b-7ff72704bd86.png)

* White: not yet executed
* yellow: currently active but no actions taken yet
* yellow/green: currently active with some actions taken
* green: completed with some actions taken
* red: executed but no rules applies

You can drill down into individual decision tables to visualize the behavior

Suppose the input data was 
* customer.risk=medium
* property.risk=low
* coverage.risk=low

The following cells would light up green

![image](https://user-images.githubusercontent.com/75703354/193958304-6487ce79-ede6-4a12-b31a-d76ee28f285d.png)

The result would be
* policy.risk=medium

