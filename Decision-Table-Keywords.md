# Decision Table Keywords
[[Different Types of Decision Tables]]

The various keywords are
Keyword|Description|Example
-|-|-
function|The decision table is defined as a function with formal arguments and a return value|function getPrice(COLORS)
entity|The decision table defines an entity and its component attributes|entity TOYS
association|The decision table defines a relationship between two entities|association TOYS->COLORS
constraints|The decision table defines constraints on the values of the attributes|constraints on color
values|The decision table defines sets of values that attributes may take|
abstract|The decision table solves a generic problem with empty placeholder functions. The user will need to supply concrete implementations of these functions that are relevant to their problem domain|allocate(RESOURCES,TASKS)
logic|The decision table is defined using prolog-style predicates. Execution is performed using unification
grammar|The decision table defines a backus-normal representation of a language grammar. This can be used for parsing expressions.
lookup|The decision table defines a lookup table
pattern|The decision table defines dynamic pattern matching rules (RETE-like)
parallel|The decision defines logic that can be processed in parallel

* [[Defining Functions]] (a self contained decision table with well defined inputs and outputs and no side effects)
* [[Defining Entities]] (the business objects and their component attributes)
* [[Defining Constraints]] (restrictions on the values that attributes can have)
* [[Defining Associations]] (relationships between entities)