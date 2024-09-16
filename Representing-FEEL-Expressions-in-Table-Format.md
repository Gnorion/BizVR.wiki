REPRESENTING DMN FEEL EXPRESSIONS IN TABLE FORMAT
 
I think we can improve the way we map expressions into BVR.
### Currently:
1. the variables are identified and added as condition names
1. the expression itself (no matter how large) becomes a single action
### Proposed
1. continue to show the variables as conditions
1. decompose the expression into its component lines and show separately in the table layout
Sometimes the expression will only be a single line, but many times it will consist of multiple lines (separated by commas) each representing a distinct step in the expression (pretty much like lines of code)
 
Here's a single expression in DMN which is really 8 distinct steps (separated by commas)

![image](https://github.com/user-attachments/assets/5060a031-b8fd-4dcd-820a-f68cf65f6a4b)

In BVR it would look like currently:

![image](https://github.com/user-attachments/assets/a8b53669-6fa4-41e9-927c-8ad8cca7fc32)

which is really not manageable even with the little popup window
 
![image](https://github.com/user-attachments/assets/f799718a-58b8-4f79-a6af-7998f1f7da1a)

I'm proposing we represent it like this:

![image](https://github.com/user-attachments/assets/a3f7bab0-30a3-441e-a5cb-3be7bd4a8ca2)

or maybe like this (if we can make the rule column bigger)

![image](https://github.com/user-attachments/assets/9aa65ac4-9def-4b48-a411-323b20023eaf)

Then on the BVR diagram you could see either this (with just the output names)

![image](https://github.com/user-attachments/assets/612fb49c-e94f-45da-bd11-f7a52722b348)

or  this (including the expressions)(depending on how you entered the rule)
![image](https://github.com/user-attachments/assets/5f911719-0324-4495-a681-4bd31ea5fe9d)

Both views have their advantages and disadvantages
 
Essentially each **contextEntry** in the FEEL parse tree would become a separate line in the table actions:

![image](https://github.com/user-attachments/assets/971c47be-2bbf-46bb-aeb6-2915a2b9af3c)

They would still be FEEL expressions at this point (since we are still DMN/BVR) but further down the road when the user wants to move to full BVR he will already have the decomposed FEEL expressions as a starting point.
In some cases (where the syntax matches ours) there would be nothing more to do. In other cases they might need to modify the syntax a bit.  But the closer BVR syntax is to FEEL syntax the more compatible the two will be.
The single DMN FEEL expression could be reconstructed from the table form when exporting as DMN as needed.
 
Here's the scheduling example (comparing BVR and FEEL) which has more complex conditions (collection bindings)
https://github.com/Gnorion/BizVR/wiki/Mapping-of-Tables-and-Expressions-(SCH015)