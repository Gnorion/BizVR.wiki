# Validation Engine as a standalone Aion app

The validation engine is actually implemented in Aion (a very powerful object oriented inference engine language)
The engine is deployed as a microservice in the BizVR Rexi environment 
If you are familiar with Aion you can write your own interface to the validation engine as follows:

![image](https://github.com/Gnorion/BizVR/assets/75703354/aafcc424-e550-423e-bea0-d3a69be80000)

Please note that in this code, you should have the appropriate functions or libraries imported or defined for getInput(), BizVRInterface.create(), BizVR_Validator, and writeOutput(). Make sure to set up these functions and imports accordingly before using this code.


# Using the BizVRValidatorGUI
This GUI is intended to be used when making modifications to the validation logic. 

It enables you see see the details of what the validation engine is actually doing

![image](https://github.com/Gnorion/BizVR/assets/75703354/538f0e95-c798-4c44-b4e0-bd65a7fcedf6)
