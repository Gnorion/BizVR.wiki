# Decision Trees

How would we represent this decision tree in BizVR.

![image](https://github.com/Gnorion/BizVR/assets/116698180/2b706e69-9b2d-445d-8381-e8b1c6e6cb32)


If you did it with a single decision table it would look something like this:

![image](https://github.com/Gnorion/BizVR/assets/116698180/068a59bc-fde0-4070-8667-fed5dc0c4921)

Which although correct makes it harder to see the underlying structure. And if there were a few more conditions it would extend along way off to the right - which also makes it unmanageable. It also means you need to have every attribute present in the conditions even if they do not apply in some situations.


But we can also represent it as a tree of decision tables. This puts the structure into the dependencies between the tables and makes each table very simple

![image](https://github.com/Gnorion/BizVR/assets/116698180/36098b42-2a3a-48ed-bfce-c64d80a0faa2)


Each table will have this general form:

Table for All Things

![image](https://github.com/Gnorion/BizVR/assets/116698180/fd0accdd-9173-40d3-ab34-8e889657c565)

Table for Red Things

![image](https://github.com/Gnorion/BizVR/assets/116698180/9dd97ab8-6e6f-49f9-a487-9148fd4847b7)

Table for Light Red Things

![image](https://github.com/Gnorion/BizVR/assets/116698180/d80d0d77-8a5d-46fe-b61f-c0a0ffce5f15)
