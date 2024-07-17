Here’s what a framework looks like in code. 
Its simply a component that contains 
1. the interface classes (iPredator and iPrey), 
1. a class that contains the rules (Frame) and 
1. any other supporting code (in this case the association class Eaten) \

There is no Main class or start method.

The method called evolve is the one that contains the inference block (posts the rules and start the chaining).

This is a public method that we will use later to invoke the rules.

Notice that there are no domain classes in the framework component.
![image](https://github.com/user-attachments/assets/426986f9-cd18-4023-a5d3-3b59aa5df980)
