# Testing with a collection of inputs
In the previous section we showed how to set up the decision for execution as a function with three input arguments (color, size and shape).
Each time you want to determine a price you need to call the decision with those three arguments.
Generally this is how most decisions are structured.

But suppose you want to invoke the decision ONCE as pass it a collection of MANY values of color, size and shape?

For example, maybe color, size and shape are characteristics of things called TOYS.
In json we might represent this as:

{
"TOYS":[
{"color": "red","shape": "square","size": "small"},
{"color": "green","shape": "round","size": "large"}
]}

At this point I recommend you make a copy of the decision.
To do this click the down arrow to export the json form of the decision model
![image](https://github.com/Gnorion/BizVR/assets/75703354/bb1dc58a-9a8b-4717-ad25-6d1fe9455271)

It will look like this. Just click the CANCEL button

![image](https://github.com/Gnorion/BizVR/assets/75703354/7c6d7af9-5ca9-4963-9f4a-a884a0fb7514)

And then exit to the project window:
![image](https://github.com/Gnorion/BizVR/assets/75703354/134630f8-b76f-4074-8014-db264d6a2031)

Now click on the up arrow to see this screen. Make sure to give the new project a distinct name and then click IMPORT:

![image](https://github.com/Gnorion/BizVR/assets/75703354/bec0ddcc-8c1e-459d-b70a-34a80bf3c001)

You should then see a copy of your decision in the project window.

Click on the decision. It should look exactly like the original.
![image](https://github.com/Gnorion/BizVR/assets/75703354/22bea0ac-2ecb-427a-a0f7-423719e0bc4f)

To handle collections of toys we will need to make three changes:
1. Inputs will need to refer to the collection TOYS rather than the individual fields color,size and shape.
2. Outputs will also need to refer to the collection TOYS
3. The decision table will need to be modified to handle the collection

Inputs and Output changes
![image](https://github.com/Gnorion/BizVR/assets/75703354/8e0235b5-5239-4fa1-ae19-c005dd55fb76)

Here are the changes to make to the decision table (we'll go through what they mean a bit further down)

![image](https://github.com/Gnorion/BizVR/assets/75703354/b62799e1-c27d-42e8-ac76-fd57805bef0b)

After making these changes, the decision diagram will look like this

![image](https://github.com/Gnorion/BizVR/assets/75703354/f17e32ba-9010-46ab-9f27-588f190c8c83)


Some explanation:
The expression (toy in TOYS} tells the decision table to apply the rules one toy at a time to every toy in the input collection.
Each toy is processed independently of every other toy. For each toy the rules will determine the price. At the end the updated TOYS collection is returned.

