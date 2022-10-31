# Example of Decisions using Functions and Methods
![image](https://user-images.githubusercontent.com/116698180/199054951-7f5534ce-5f86-4bae-b1be-a61e1f6af5e1.png)
## Main Decision Table - Determines Tax
The use of {toy in TOYS where type='game'} will cause the rules to be applied to every instance of toy that is a game.

The price of each toy is determined by invoking the **function** determinePrice passing it a single instance of TOY.

![image](https://user-images.githubusercontent.com/116698180/198904160-77105068-ef6d-4128-906f-d3fbb9c1625c.png)
## Function to Determine Price
This function invokes the **instance method** determineSize() on the instance of TOY. No arguments are passed to the method. The parentheses are required to distinguish the method from a property.

![image](https://user-images.githubusercontent.com/116698180/199055289-97187ec2-1909-4662-b809-496bed3b1882.png)
## Method to Determine Size
This instance method determines the size of a TOY based on its length, height and weight.
![image](https://user-images.githubusercontent.com/116698180/199055631-f58334fa-f9b8-43a2-b24f-31b8915c7f6a.png)

