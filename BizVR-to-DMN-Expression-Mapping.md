# BizVR to DMN Expression Mapping

DMN Specification is here: https://www.omg.org/spec/DMN/1.2/PDF 
* * [[BizVR to DMN Collection Mapping]]
* * [[BizVR to DMN Ranges Mapping]]
* * [[BizVR to DMN Iteration Mapping]]
* * [[BizVR to DMN Strings Mapping]]
* * [[BizVR to DMN Numbers Mapping]]
* * [[BizVR to DMN Temporal Mapping]]



Example | Return value
-- | --

FEEL Expression | Value
-- | --
5 in ( [5..10] ) |true
5 in ( 4, 5, 6 ) |true
5 in ( <5, >5 ) |false
2012-12-31 in ( ( 2012-12-25..2013- 02-14 ) ) |true
decimal(1, 2) |1.00.25 + .2 0.45.10 * 30.00 |3.0000
1 + 3/2*2 - 2**3 |-4.0 
1/3 |0.3333333333333333333333333333333333
decimal(1/3, 2) |0.33
1 = 1.000 |true
1.01/2 |0.505
decimal(0.505, 2) |0.50
decimal(0.515, 2) |0.52
1.0*10**3 |1000.0

Name(parameters) Parameter
Domain
Description |Example
