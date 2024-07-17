# RESOLVING MISMATCHED VARIABLE NAMES IN BIG DECISIONS - IDEA FOR DISCUSSION
When you have a big decision with lots of variable names being set and tested (like USERV) its very easy to misspell one or two or just forget to refer to them. 
VV will warn you if it finds a variable that is set but not tested. 

But that still leaves the user with the problem of trying to figure out:
1. did I just forget to test that variable somewhere or
1. did I misspell the variable somewhere else or
1. is it an unneeded variable
Currently there is no easy place to see all the variables in the decision (inputs, intermediate, output)
 
Maybe its worth having VV generate a cross reference listing of all the attributes and where they are tested and set.
 
Something like this

![image](https://github.com/user-attachments/assets/544792ce-4fa8-476c-a9cf-6088e5fb68a6)

Currently VV puts this section (J30) in the results file (though it does not yet get displayed in the BizVR tabs)

![image](https://github.com/user-attachments/assets/844736c5-cb63-4e8e-a069-e7086b51c90f)


If you think it would be helpful I could add more fields to this report section