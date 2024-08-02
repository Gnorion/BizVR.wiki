# Validator Report Sections
Summary of VV Report Sections (clicking the section number in blue will show an example - will add more blue)

* [[Rule Validation]]
* [Tutorial Using The Validation Tool](https://github.com/Gnorion/BizVR/wiki/Tutorial---Using-The-Validation-Tool)

Section|Title|Description
-|-|-
J0|[[Validation Summary]]|Summarizes the state of the decision model
[J8](https://github.com/Gnorion/BizVR/wiki/Checking-the-rules-for-constraint-violations) |constraint violations		|Identifies any violations of constraints supplied in the form of constraint tables
[J9](https://github.com/Gnorion/BizVR/wiki/Checking-the-rules-for-redundancies) |compression analysis 		|Identifies redundant rules
[J10](https://github.com/Gnorion/BizVR/wiki/Checking-the-completeness-of-the-rules) |completeness			|Identifies missing rules.
J11|dependency				|Graph of the dependencies between the rules in the decision
[J12](https://github.com/Gnorion/BizVR/wiki/Checking-the-consistency-of-the-rules) |consistency			|Identifies any conflicts between rules	
J13 |untested attributes		|Identifies any attributes never tested in the condition of any rule nor specified as a decision output
J14 |catalog    	 		|Catalog of decision components
J15 |rules in json format      		|The rules as json format
[J16](https://github.com/Gnorion/BizVR/wiki/J16-Rules-As-Text) |rules as text			|Lists all the rules in natural language format
J17 |original parts 			|Lists the original unsimplified conditions
J18 |parts 				|Lists conditions by attribute within each rule. For each attribute tested the conditions are simplified where possible
J19 |gaps 				|Identifies values of attributes not covered by any rule
J20 |mismatches				|Identifies any mismatches between values set in actions and tested in conditions
J21 |rule action values not tested	|Identifies values set by rule actions that are never tested by other rules (excludes declared decision outputs)
J22 |rule condition values not set	|Identifies any values tested in conditions that are not set by any rule (excludes declared decision inputs)
J23 |decision input values handled	|Identifies values of declared inputs that are handled by the decision
J24 |decision input value gaps		|Identifies values of the decision inputs that are not tested by the rules
[J25](https://github.com/Gnorion/BizVR/wiki/Validation-Statistics) |statistics         		|Statistics
J26 |decision inputs not tested         |Identifies any declared decision inputs that are never tested in a rule condition
J27 |decision outputs not set		|Identifies any declared decision outputs that are never set in a rule action
J28 |attributes tested but not set	|Identifies attributes tested in rule conditions but not set in rule actions
J29 |values set but not tested  	|Lists the values of any attribute that is set in an action but not tested in a condition (may duplicate J21)
J30 |attributes 			|Lists all attributes in the decision including name, type and values. 
[J31](https://github.com/Gnorion/BizVR/wiki/Automatic-Generation-of-Test-Cases-in-JSON-Format-Using-Validator) |testcases				|Provides a test case for every combination of the values of the declared inputs based on the values (or ranges) actually tested in the rules.  
[J32](https://github.com/Gnorion/BizVR/wiki/Comparing-Decision-Models) |differences                        |Provides a list of the differences between two decisions
[J33](https://github.com/Gnorion/BizVR/wiki/Forward-and-Backward-Chaining-Analysis)|Inferencing|List the forward and backward paths connecting the inputs to the outputs

NOTE: ambiguities and incompleteness should be resolved in order to get a comprehensive set of test cases

## JSON Format
### Summary Section
![image](https://github.com/Gnorion/BizVR/assets/116698180/418a4d52-db2d-4a59-a7ae-cf54cd238391)

### Detailed Sections
![image](https://github.com/Gnorion/BizVR/assets/116698180/7db22ddc-9463-4752-863e-d785a63d04b0)
