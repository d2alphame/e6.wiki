# Operators
## The Ternary Operator
The ternary operator `(?:)` evaluates the boolean expression on its left, returns the middle expression if it is true, and returns the expression on the right if it is false.
```
42 => $age as int;
string $output = $age >= 18 ? "Old enough" : "Too young";    --- Now $output = "Old enough"
say $output
```
Note the spaces around the `'?'` and the `':'`. They are required.
```
42 => $age as int;
string $output = $age >= 18 ?"Old enough":"Too young";        --- Wrong
string $output = $age >= 18?"Old enough" : "Too young;        --- Also wrong
```


## The Move Operator
The move operator `(=>)` 'moves' the value of the expression on the left into the variable on the right. It assigns values to variables except it swaps the operands
```
int $a_number;
25 => $a_number;            --- Exactly the same as saying $a_number = 25
```


## The 'in' Operator
This is an alias for multiple `||`. Here is an example use
```
int $i = 10;
while($i) {
    next if($i in [3, 7]) else say $i;            --- Skip 3 and 7
    $i++
}

--- The above is exactly the same as saying
int $i = 10;
while($i) {
    next if($i == 3 || $i == 7) else say $i;
    $i++
}
```