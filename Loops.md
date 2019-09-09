# Loops
There are different kinds of loops. `while` loops execute as long as a condition is true, `until` loops execute as long as a condition is false, `for` loops will execute a given number of times. The `loop` statement can be used for infinite loops. A code block _may_ also be considered a loop as `break` and `redo` can be used inside them.

The `until` loop is exactly the same as `while not`.
```
while(COND) {
    --- do stuff here while COND is true
}
```
```
until(COND) {
    --- do stuff until COND becomes true
}
```
The `until` can also be rewritten as
```
while not(COND) {
    --- same as until
}
```
```
loop {
    --- This is an infinite loop
}

while(true) {
    --- This is also an infinite loop
}

until(false) {
    ---- And so is this
}


{
    --- This can be considered as a loop because
    --- 'break' and 'next' can be used here
}
```
Loops, like the conditional statements can be used in a single line and a statement modifiers:
```
$x = 20;
say "Too much" while($x > 10);
```
