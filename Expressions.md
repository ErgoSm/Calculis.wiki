When creating a calculated element, arithmetic expressions, logical expressions and functions can be used. All these components can interact with each other in an intuitive way.
## Arithmetic expressions
They include addition, subtraction, multiplication and division operations. In general , an arithmetic operation consists of two operands and one operator:
```
<operand1> <operator> <operand2>
```
The following symbols can act as an \<operator\>:
- addition: +
- subtraction: -
- multiplication: *
- division: /

A numeric constants, element names and functions can be used as an \<operand\>-s.
You can use parentheses to prioritize an arithmetic operation: (); in this case, the expression placed in parentheses will have a higher priority. The result of an arithmetic operation is a **floating point number**.
## Logical expressions
The result of the comparison expression is a binary number that takes the value True/False. The comparison operation consists of two operands and one operator:
```
<operand1> <operator> <operand2>
```
The following operators can be used as an \<operator\>:
- greater than: >
- less than: <
- greater than or equal to: >=
- less than or equal to: <=
- equal to: =
- not equal to: <>
Numeric constants, tag names, and functions can be used as \<operand\>-s. The result of a logical operation is always a **floating point number**.
## Types conversion
The results of logical operations can be used as part of arithmetic expressions and as arguments to functions. Type conversion is performed implicitly whenever it is required, depending on the context of the expression. The conversion is performed as follows:
```
0 <-> False
Not 0 <-> True
```
## Functions
The functions also allow you to specify an algorithm for calculating the value of an element. The syntax of an expression for a function is as follows:
```
NAME(arg1;arg2;...;argN)
```
where _NAME_ - is the name of the function;
_arg1, arg2, ... argN_ - are arguments 1...N. Arguments can be constants, other elements, logical or arithmetic expressions, as well as other functions. Functions also can be part of an arithmetic or logical expression, as well as act as an argument for other functions.
Calculis contains two types of functions: [standard](https://github.com/ErgoSm/Calculis/wiki/standard-functions) that calculates the values based on the values of arguments, and [temporal](https://github.com/ErgoSm/Calculis/wiki/temporal-functions), that contain the time dimension and may also depend on its own previous values.