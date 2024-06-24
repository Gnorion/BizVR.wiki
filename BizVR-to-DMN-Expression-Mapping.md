# BizVR to DMN Expression Mapping

DMN Specification is here: https://www.omg.org/spec/DMN/1.2/PDF 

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


Example | Return value
-- | --
string length(“Learn DMN in 15 minutes”) | 23
upper case(“Learn DMN in 15 minutes”) | “LEARN DMN IN 15 MINUTES”
lower case(“Learn DMN in 15 minutes”) | “learn dmn in 15 minutes”
substring(“Learn DMN in 15 minutes”, 7, 3) | “DMN”
replace(“Learn DMN in 15 minutes”, “DMN”, “FEEL”) | “Learn FEEL in 15 minutes”
contains(“Learn DMN in 15 minutes”, “DMN”) | true
contains(“Learn DMN in 15 minutes”, “FEEL”) | false
string(123) | “123”


Example | Return value
-- | --
abs(-1) | 1
even(2) | true
even(3) | false
odd(4) | false
odd(5) | true
sqrt(9) | 3.0


Example | Return value
-- | --
date(“2020-12-31”) | [2020, 12, 31]
date(2020, 12, 31) | [2020, 12, 31]
time(“14:59:59”) | [14, 59, 59]
time(14, 59, 59) | [14, 59, 59]
date and time(“2020-12-31T14:59:59”) | [2020, 12, 31, 14, 59, 59]
date and time(2020, 12, 31, 14, 59, 59) | [2020, 12, 31, 14, 59, 59]
day of week(date(“2020-12-31”)) | “Thursday”
month of year(date(“2020-12-31”)) | “December”
week of year(date(“2020-12-31”)) | 53


Example | Return value
-- | --
concatenate([1, 2, 3], [4, 5]) | [1, 2, 3, 4, 5]
count([1, 2, 3, 4, 5]) | 5
distinct values([1, 1, 2, 2, 3, 3, 4, 5]) | [1, 2, 3, 4, 5]
flatten([1, [2, 3], [4, 5]]) | [1, 2, 3, 4, 5]
max([1, 2, 3, 4, 5]) | 5
mean([1, 2, 3, 4, 5]) | 3
min([1, 2, 3, 4, 5]) | 1
reverse([1, 2, 3, 4, 5]) | [5, 4, 3, 2, 1]
sort([5, 4, 1, 2, 3]) | [1, 2, 3, 4, 5]
sum([1, 2, 3, 4, 5]) | 15
index of([“a”, “b”, “c”, “d”, “e”, “f”], “c”) | 3
append([1, 2, 3, 4, 5], 6) | [1, 2, 3, 4, 5, 6]
list contains([1, 2, 3, 4, 5], 5) | true
list contains([1, 2, 3, 4, 5], 6) | false
remove([“a”, “b”, “c”, “d”, “e”, “f”], 2) | [“a”, “c”, “d”, “e”, “f”]
sublist([1, 2, 3, 4, 5], 2, 3) | [2, 3, 4]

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
Description Example
substring(string, startposition, length?)
string, number1
return length (or all)
characters in string,
starting at start position.
1
st position is 1, last
position is -1
substring("foobar",3) = "obar"
substring("foobar",3,3) = "oba"
substring("foobar", -2, 1) = "a"
string length(string) string return length of string string length("foo") = 3
upper case(string) string return uppercased string upper case("aBc4") = "ABC4"
lower case(string) string return lowercased string lower case("aBc4") = "abc4"
substring before
(string, match)
string, string return substring of string
before the match in
string
substring before("foobar", "bar") = "foo"
substring before("foobar", "xyz") = ""
substring after
(string, match)
string, string return substring of string
after the match in string
substring after("foobar", "ob") = "ar"
substring after("", "a") = ""
replace(input, pattern,
replacement, flags?)
string2
regular expression
pattern matching and
replacement
replace("abcd", "(ab)|(a)", "[1=$1][2=$2]") =
"[1=ab][2=]cd"
contains(string, match) string does the string contain
the match?
contains("foobar", "of") = false
starts with(string, match) string does the string start with
the match?
starts with("foobar", "fo") = true
ends with(string, match) string does the string end with
the match?
ends with("foobar", "r") = true
matches(input, pattern,
flags?)
string2 does the input match the
regexp pattern?
matches("foobar", "^fo*b") = true
split( string, delimiter ) string is a string,
delimiter is a
pattern2
Splits the string into a list
of substrings, breaking at
each occurrence of the
delimiter pattern.
split( “John Doe”, “\\s” ) = [“John”, “Doe”]
split( “a;b;c;;”, “;” ) = [“a”,”b”,”c”,””,””]