# BizVR Entity Relationship Diagram
[[BizVR Entity Relationship Diagram Extended for Expressions]]
![image](https://github.com/Gnorion/BizVR/assets/116698180/9ebfd42d-4d4c-4f8b-9a58-8b28d29ab673)

![image](https://github.com/Gnorion/BizVR/assets/116698180/04afb80d-a1db-4fdb-a1e0-a44eeef9b0db)

## Mermaid Script for Diagram
```
erDiagram 
          Workspace ||--o{Project :"has zero or more"
          Project ||--o{ Decision :"has zero or more"
          Decision ||--o{ Ruleset :"has zero or more"
          Ruleset ||--o{ Rule : "has zero or more"
          Rule ||--o{ Condition :"has zero or more"
          Rule ||--o{ Action : "has zero or more"
          Decision ||--o{Input : "has zero or more"
          Decision ||--o{Output : "has zero or more"
          Decision ||--o{Constraint : "has zero or more"
          Decision ||--o{PossibleValue : "has zero or more"
          Condition ||--o{ConditionPart : "has zero or more"
          Condition ||--o{ConditionExpression : "has exactly one"
          ConditionPart ||--o{Operator : "has one"
          ConditionPart ||--o{ValueExpression : "has one"
          Action ||--o{Attribute : "has one"
          Action ||--o{ActionValue : "has one"
```

Catalogs and Assets
```
erDiagram
    USERID ||--o{ WORKSPACE  : "has one or more CATALOG entry"
    WORKSPACE ||--o{ PROJECT : "has zero or more assets where fldType = BIZ-VR-PROJECT  "
    PROJECT ||..o{ DECISION : "has zero or more ASSET-DECISION-TABLE assets"
    DECISION ||..o{ TABLE : "has zero or more ASSET-TABLE assets"        
    TABLE ||..o{ RULE : "has zero or more rules in the fldContent property of the ASSET-TABLE" 
```
