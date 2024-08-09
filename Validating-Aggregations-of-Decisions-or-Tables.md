
VV is really very simple. It just takes whatever rules you throw at it and will apply its validation logic.

It doesn’t care if there is one rule per table or a thousand rules per table.

It doesn’t even care if you got those rules from a dozen different decisions, or whether some came from DMN and some from XLSX and some from BVR.

It just analyzes that set and tells you if there is anything wrong in three main categories:

* Consistency: do any rules conflict?

* Completeness: are there missing rules?

* Redundancy: are there unnecessary rules.



Currently you have the option to send all the tables in a single decision or you can send just one table. 
There is a validate button at the decision level 
![image](https://github.com/user-attachments/assets/ba2af7af-802a-4396-911a-218ce9900a14)
 and a different one at the table level 
![image](https://github.com/user-attachments/assets/4ff5f9f8-2756-4be5-a241-17ec41310f1d)




The option we don’t yet have is to send in an arbitrary set of tables. They could be part of the same decision or they could be from different decisions.