# Category A->A Example (NEEDS REVISION)

Applying rules independently to every instance in a collection to modify or delete that instance (effectively looping through the elements of a collection). Necessitates revisiting any element that is modified.

**these are really examples of AxBxC->D**
## Approach 1 - Standard DTs
![image](https://user-images.githubusercontent.com/116698180/200218668-e138c578-2326-42af-bea8-52dae0c16c31.png)

DT1 Creates three collections. One each for colors, sizes and shapes.

DT2 uses these three collections to generate the cross product of the colors, sizes and shapes i.e 3x2x2 = 12 different toys

### Generate Toys instances
![image](https://user-images.githubusercontent.com/116698180/200219031-37872aec-824c-484c-99b4-f2d3cd0be20e.png)
### Define Colors, Sizes and Shapes
![image](https://user-images.githubusercontent.com/116698180/200219107-8c125ee4-be3d-4f98-959b-ae2dfdbf0190.png)


## Approach 2 - Functions
DT3 is a standard decision table that invokes a function to generate all the combinations of colors, sizes and shapes.
The choice of colors, sizes and shapes are also obtained by making function calls

![image](https://user-images.githubusercontent.com/116698180/200220592-a409f6ff-dbd6-45fb-bcab-8a4e31f92d83.png)

## Approach 3 - Collections as Input
![image](https://user-images.githubusercontent.com/116698180/200465711-7eb75785-4861-44b1-ac7b-d57f32e3ea63.png)

## Approach 4 - Collection Cross Product As Input
![image](https://user-images.githubusercontent.com/116698180/200465663-f0afa7e5-9153-4f83-826e-af64e7cad532.png)



