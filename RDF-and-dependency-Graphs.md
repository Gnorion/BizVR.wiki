In this table there are some dependencies. Color, size and shape all affect the price.

![image](https://github.com/user-attachments/assets/72817184-1756-4cf6-b404-68eb52573cee)

This can be represented in RDF format as predicates as follows
```
{
"TRIPLES":[
    {"predicate":"affects","subject":"color","object":"price"},
    {"predicate":"affects","subject":"size","object":"price"},
    {"predicate":"affects","subject":"shape","object":"price"}
    ]
}

```
