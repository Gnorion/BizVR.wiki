Numbers
Numbers in FEEL are based on the [IEEE 754-2008](http://ieeexplore.ieee.org/document/4610935/) Decimal 128 format, with 34 digits of precision. Internally, numbers are represented in Java as [BigDecimals](https://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html) with MathContext DECIMAL128. FEEL supports only one number data type, so the same type is used to represent both integers and floating point numbers.

FEEL numbers use a dot (.) as a decimal separator. FEEL does not support -INF, +INF, or NaN. FEEL uses null to represent invalid numbers.



**OPTIONAL**

Scientific:  suffix e<exp> or E<exp>. For example, 1.2e3 is the same as writing the expression 1.2*10**3, but is a literal instead of an expression.

Hexadecimal: prefix 0x. For example, 0xff is the same as the decimal number 255. Both uppercase and lowercase letters are supported. For example, 0XFF is the same as 0xff.
