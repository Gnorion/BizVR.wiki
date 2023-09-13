# Complex Decision Example

Suppose you have a decision with a large number of decision tables such as this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/a0573dbd-960b-4442-89d3-8c1f5ef62e17)

After analysis by the validation engine we can see the following:

![image](https://github.com/Gnorion/BizVR/assets/75703354/40255eed-0c31-4d09-b712-eb715ddfadda)

The five decision tables shown in orange and red play don't use any of the blue decision inputs (or any values derived from those inputs). Its not necessarily an error; they might be checking system variables such as the date rather than input variables. If that's the case it may be better to show it explicitly as an input. In any case they should be reviewed. 

![image](https://github.com/Gnorion/BizVR/assets/75703354/d85731c5-db99-4932-910e-393eaffc2a20)


Furthermore DT11 and DT10 do not affect the green output result at all and are either not needed or contain errors. 

If this were modeled using DMN, the diagram might look like this:

![image](https://github.com/Gnorion/BizVR/assets/75703354/8b866e1b-1a46-49b7-9ed5-11111ff1d248)

