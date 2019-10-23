# Operators
The ternary operator `(?:)` evaluates the boolean expression on its left, returns the middle expression if it is true, and returns the expression on the right if it is false.
```
42 => $age as int;
string $output = $age >= 18 ? "Old enough" : "Too young";    --- Now $output = "Old enough"
say $output
```
Note the spaces around the '?' and the ':'. They are required.
```
42 => $age as int;
string $output = $age >= 18 ?"Old enough":"Too young";        --- Wrong
string $output = $age >= 18?"Old enough" : "Too young;        --- Also wrong
```