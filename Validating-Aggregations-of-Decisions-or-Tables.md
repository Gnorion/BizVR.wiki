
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

At the moment, tables live inside decisions which live inside projects which live inside workspaces in a hierarchical fashion.
In the future BVR will support the concept of **Domains** which allow arbitrary groupings of decisions or tables.
So while a decision can only part of a single project it can be a member of any number of domains.

Generally a Domain would imply some meaningful relationship between its members but you can make that relationship anything you like.

For example you could have a domain for healthcare related decisions:

![image](https://github.com/user-attachments/assets/994a535d-d581-4f83-9c6b-0fdde352ee7c)

Or one for decisions that use resource allocation in different fields

![image](https://github.com/user-attachments/assets/cf1912f8-09a5-4d77-b34e-bd3c9bd26cb4)

![image](https://github.com/user-attachments/assets/80a44a83-962a-40c5-8cc4-d7f19c4808ee)

![image](https://github.com/user-attachments/assets/c2f7fb0b-7d33-4938-8b19-198fd8eddbc9)

