# BizVR to DMN Expression Mapping

BizVR|DMN
-|-
`{color in (red,green,blue},number in {1,2,3,)}`| equivalent Feel expression (if there is one)
`{p in Persons, c in Cars where p.colorPref=c.color }`| 
`day of year( date )` |`day of year( date )` 
`day of week( date ) `|`day of week( date ) `
`?`|`before(range1,range2)`
`?`|`includes(range, point)`
`?`|`before(point, range) /  before(range, point)`
`?`|`after(point, range) /  after(range, point)`
`?`|`finishes(point, range)`
`?`|`finished by(range, point)`
`?`|`starts(point, range)`
`?`|`includes(range, point)`
`?`|`during(point, range)`
`?`|`started by(range, point)`
`?`|`before(range1,range2)`
`?`|`after(range1, range2)`
`?`|`meets(range1, range2)`
`?`|`met by(range1, range2)`
`?`|`overlaps(range1, range2)`
`?`|`overlaps before(range1, range2)`
`?`|`overlaps after(range1, range2)`
`?`|`finishes(range1, range2)`
`?`|`finished by(range1, range2)`
`?`|`includes(range1, range2)`
`?`|`during(range1, range2)`
`?`|`starts(range1, range2)`
`?`|`started by(range1, range2)`
`?`|`coincides(range1, range2)`
`?`|`for i in [1, 2, 3, 4, 5] return i * i`
`?`|`some i in [1, 2, 3, 4, 5] satisfies i > 4`

