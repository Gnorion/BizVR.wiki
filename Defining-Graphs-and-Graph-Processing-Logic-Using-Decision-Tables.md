# Defining Graphs and Graph Processing Logic Using Decision Tables

This graph:

![image](https://github.com/Gnorion/BizVR/assets/75703354/f6559a47-ba1c-4a9f-9a54-b7b924ffbb01)

could be represented using this decision table:

![image](https://github.com/Gnorion/BizVR/assets/75703354/cdd5629e-59dc-4660-b0c0-43e4ccbeb1e8)

We can easily add arbitrarily many properties for the nodes and edges.

This can also be represented as a json structure:
```js
{
  "nodes": [
    { "id": "mike", "label": "mike" },
    { "id": "richard", "label": "richard" },
    { "id": "ryan", "label": "ryan" },
    { "id": "jonathan", "label": "jonathan" }
  ],
  "edges": [
    { "source": "mike", "target": "richard", "label": "parent", "color": "red" },
    { "source": "richard", "target": "ryan", "label": "sibling", "color": "blue", "style": "dotted" },
    { "source": "richard", "target": "jonathan", "label": "sibling", "color": "blue", "style": "dotted" }
  ]
}
```

Or as a GraphViz definition:
```js
digraph U {size="20,20";
    mike->richard	[label=parent,color=red]
    richard->ryan	[label=sibling,color=blue,style=dotted]
    richard->jonathan	[label=sibling,color=blue,style=dotted]
}
```

[[A More Complex Graph]]