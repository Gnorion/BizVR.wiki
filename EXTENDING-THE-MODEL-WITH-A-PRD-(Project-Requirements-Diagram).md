EXTENDING THE MODEL WITH A PRD (Project Requirements Diagram)

Both BVR and DMN support the notion of the DRD (a diagram that shows the dependencies between tables in a single decision

Because everything in BVR is based on the input-process-output model we can draw the same kinds of dependency diagrams at any level.

Currently we draw the diagram at the decision level showing the dependencies between the tables that comprise the decision.
For example here's a diagram of a single decision (D1) that has four decision tables)

![image](https://github.com/user-attachments/assets/d78ffc74-2d15-4a43-ac10-ac45632bfa81)

This decision might be one of three decisions that together make up the project (P1)

![image](https://github.com/user-attachments/assets/5007c908-b27e-4d10-93f4-a510807a2762)

We can also use the same diagramming mechanism to show the composition of the entire project:

![image](https://github.com/user-attachments/assets/2614ab00-8940-4ce1-94b2-c695bdb7668c)

In this diagram we are showing the dependencies between the DECISIONS instead of the TABLES but the process is the same.

In principle we could do the same thing by going down a level to the rules that make up each table and show a diagram of the dependencies between the attributes. Although with a lot of rules and attributes this might become rather large.

Here's the detailed attribute diagram for Decision 1

![image](https://github.com/user-attachments/assets/69355b77-e53a-4b67-a62c-2e0f006be3ef)

If it turned out that some of the decisions in the project were unrelated (i.e. they don't share any attributes) then we'd see a diagram like this where Decision 4 is not connected to the the other decisions.

![image](https://github.com/user-attachments/assets/0ef21280-cb76-4770-9b0d-a3bb98a5a769)

