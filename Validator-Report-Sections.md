# Validator Report Sections
Summary of VV Report Sections shown in the order they appear in the results json file
Section|Title|Description
-|-|-
J12 |conflict analysis	|Identifies any conflicts between rules	
J10 |completeness	|Identifies missing rules
J9 |compression analysis 	|Identifies redundant rules
J30 |attributes 	|Lists all attributes in the decision including name, type and values. 
J16 |rules as text	|Lists all the rules in natural language format
J13 |untested attribute analysis	|Identifies any attributes never tested in the condition of any rule nor specified as a decision output
J18 |parts 	|Lists conditions by attribute within each rule. For each attribute tested the conditions are simplified where possible
J19 |gaps 	|Values of attributes not covered by any rule
J20 |mismatches		|Identifies any mismatches between values set in actions and tested in conditions
J21 |rule outputs not tested	|Identifies values set by rule actions that are never tested by other rules(excludes declared decision outputs)
J22 |rule inputs not set	|Identifies any values tested in conditions that are not set by any rule (includes decision inputs)
J23 |decision input values handled	|Identifies values of declared inputs that are handled by the decision
J24 |decision input value gaps	|Identifies any values of the decision inputs that are not tested by the rules
J8 |constraint violations	|Any violations of constraints supplied in the form of constraint tables
J26 |decision inputs not referenced	|Identifies any declared decision inputs that are never tested in a rule
J27 |decision outputs not set	|Identifies any declared decision outputs that are never set in a rule action
J28 |attributes referenced but not set	|Identifies attributes tested in rule conditions but not set in rule actions
J31 |testcases		|Provides a test case for every combination of the values of the declared inputs based on the values (or ranges) actually tested in the rules) 

NOTE: ambiguities and incompleteness should be resolved in order to get a comprehensive set of test cases