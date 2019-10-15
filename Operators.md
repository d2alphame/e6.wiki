# Arithmetic operators
```
+    --- Adds 2 numbers
-    --- Subtract one number from another
*    --- Multiply 2 numbers
/    --- Divides 2 numbers and returns a double-precision number
%    --- Divides 2 integers and returns the integer remainder
//   --- Divides 2 numbers and returns the integer quotient
%%   --- Divides 2 numbers and returns the double-precision remainder
**   --- Exponentiation
~    --- Exchange the values of 2 variables
```

# Bitwise Operators
```
&    --- and
|    --- or
!    --- not
^    --- xor
>>   --- shift right
<<   --- shift left
%>   --- rotate right
<%   --- rotate left
```
Note that the bitwise operators only work on integers.

# Boolean Operators
```
&&   --- and
||   --- or
```
The boolean operators short-circuit. This means `||` returns `true` if the left-hand side is true and doesn't bother evaluating the right-hand side. The right-hand side is only evaluated when the left is false. Also, `&&` returns `false` if the left side is `false` and doesn't evaluate the the right. The expression on the right is only evaluated when the left-hand side is true.