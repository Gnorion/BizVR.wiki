BizVR and Business Process Orchestration
It occurred to me that we could use the decision diagram equally well to represent a process flow:

![image](https://github.com/Gnorion/BizVR/assets/116698180/2554f14b-0fd3-4e6e-9458-83ce1b6bdf1a)

Just need to make slight changes to the shapes:

![image](https://github.com/Gnorion/BizVR/assets/116698180/017e0d0d-ee8b-4012-b00e-b328222aa1e4)

We'll need a way to declare that the decision represents a process flow and that inputs and outputs represent different states of the process. Whenever a task has more than one possible output state then it must be a branching point and would need to be shown as a diamond.

Execution of a process flow would, of course, be different from executing a decision.
Decisions are stateless whereas processes are stateful.
When a task calls for asynchronous external interaction, the state of the system needs to be preserved until that task is completed and then the flow continues from that point with the additional data.
For example Task 3 might contain:
![image](https://github.com/Gnorion/BizVR/assets/116698180/8724f939-005e-4009-9238-aeb44733ae71)
