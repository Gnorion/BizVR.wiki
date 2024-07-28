Suppose you have this DMN model

![image](https://github.com/user-attachments/assets/84f4834b-adca-4733-9c05-5bdf59f6f9b5)

Which contains these (artificial) rules

DT1: R1: if A = 'x' then C is 'x'    
DT1: R2: if B = 'x' then D is 'x'    
DT2: R1: if D = 'x' then E is 'x'    
DT3: R1: if X = 'x' then Z is 'z1'    
DT3: R2: if Y = 'y' then Z is 'z2'      

Do you see anything wrong with the model?

Lets look at it in BVR (which can be done simply by importing the DMN model)

![image](https://github.com/user-attachments/assets/bf81dabd-16f4-46c7-9677-6429cc2254a7)

* The original DMN diagram showed the tables are related as DT2->DT1->DT3.
* However the BVR diagram shows this is **not** the case.
* The DMN diagram is completely wrong! 
* DT3 is not connected at all to the other tables.
* DT2 depends on DT1 (and not the other way around as the DMN diagram shows)


