# Creating Named Collections
Assume there are collections called PERSONS and DUCKS.
We can now define some subsets of these collections:
```
HungryPersons = {p in PERSONS where p.hungry  = true}                    // defines a collection of hungry persons
RoastDucks    = {d in DUCKS   where d.roasted = true and d.weight > 10}  // defines a collection of roast ducks
```
NOTES: 
* These two expressions are definitions 
* They are not executed until HungryPersons or RoastDuck is referenced in a rule
* At that point membership of the collections is determined.

Then in a rule we might use reference the collections of hungry  persons and roast ducks:
```
{d in RoastDucks, p in HungryPersons  where rd.price < p.priceLimit}
```
This would generate pairs (one roast duck, one hungry person) to be processed by subsequent rules.



TODO
SuitableDuck is any AffordableDuck 
		where AffordableDuck.isTasty
