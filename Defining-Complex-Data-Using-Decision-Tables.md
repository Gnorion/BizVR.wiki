# Defining Complex Data Using Decision Tables

How would we define more complex data structures?

For example suppose we have a collection of children each of whom has a collection of toys.
In json this might look like:
```
{"CHILDREN":[
   {"name":"Billy","age":9,
    "TOYS":[
    {"color":"red","size":"small","shape":"square"},
    {"color":"green","size":"small","shape":"square"}]
   },
   {"name":"Mary","age":7,
    "TOYS":[
    {"color":"blue","size":"large","shape":"round"},
    {"color":"blue","size":"large","shape":"square"}]
   }
 ]
}
```

How can we define this kind of nested structure using tables?

We can do it with three tables:

![image](https://github.com/Gnorion/BizVR/assets/75703354/f56233ba-8bb0-4858-a132-2a82215d673a)

The first table creates the children:

![image](https://github.com/Gnorion/BizVR/assets/75703354/598c4197-3346-4fea-979f-9ed77ba7e0d7)

TOYS is left empty since its a collection that will be filled in by a subsequent table.

The other two tables fill in the details of the toys for each child.

![image](https://github.com/Gnorion/BizVR/assets/75703354/82601ff8-d498-4cb8-a5e7-16aacb2f9e99)


NOTE: You can also combine Billy and Mary into a single table if you prefer

We can also add a table for additional collections that belong to the CHILDREN (for example FRIENDS)

![image](https://github.com/Gnorion/BizVR/assets/75703354/59b4ffe5-42a8-4510-8aed-c0819c424315)

To get this json

```
{"CHILDREN":[
   {"name":"Billy","age":9,
    "TOYS":[
    {"color":"red","size":"small","shape":"square"},
    {"color":"green","size":"small","shape":"square"}],
   "FRIENDS":[{"name":"Jimmy"}]
   },
   {"name":"Mary","age":7,
    "TOYS":[
    {"color":"blue","size":"large","shape":"round"},
    {"color":"blue","size":"large","shape":"square"}],
   "FRIENDS":[{"name":"Jenny"},{"name":"Sarah"}]
   }
 ]
}
```

