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
++   --- Increments its operand
--   --- Decrements its operand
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
`    --- bit test
``   --- bit set
`!   --- bit clear
`?   --- bit complement
```
Note that the bitwise operators only work on integers.

# Boolean Operators
```
&&   --- and
||   --- or
```
The boolean operators short-circuit. This means `||` returns `true` if the left-hand side is true and doesn't bother evaluating the right-hand side. The right-hand side is only evaluated when the left is false. Also, `&&` returns `false` if the left side is `false` and doesn't evaluate the the right. The expression on the right is only evaluated when the left-hand side is true.

`&&` can be used as an alias for `if` and `||` as an alias for `unless` (or `if not`). So its perfectly okay to do the following.
```
    $x > 5 && say "$x is greater than 5";
    $age > 18 || say "Sorry bub, you're too young";
```

# Relational Operators
```
>        --- Greater than
<        --- Less than
==       --- Equals to
!=       --- Not equals to
<=       --- Less than or equals to
>=       --- Greater than or equals to
```

# Miscellaneous Operators
```
?:       --- The ternary operator. Behaves like if-then-else
=        --- Assignment operator. For assigning values to variables
=>       --- Move operator. Also for assigning values to variables
in       --- Alias for multiple '||'
has      --- Same as 'in'. Alias for multiple '||'
excludes --- The opposite of 'in' and 'has'. Same as 'not in'
```
### Note on binary and ternary operators
It should be noted that the spaces surrounding binary and ternary operators are required;
```
    $answer_to_question_of_life = 42-$my_age;    --- Wrong. Missing spaces
    $answer_to_question_of_life = 42 - $my_age;  --- Correct
```