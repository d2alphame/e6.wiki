# Loops
There are different kinds of loops. `while` loops execute as long as a condition is true, `until` loops execute as long as a condition is false, `for` loops will execute a given number of times. The `loop` statement can be used for infinite loops. A code block _may_ also be considered a loop as `break` and `redo` can be used inside them.

The `until` loop is exactly the same as `while not`.
```
while(COND)
    --- do stuff here while COND is true
end
```
```
until(COND)
    --- do stuff until COND becomes true
end
```
The `until` can also be rewritten as
```
while not(COND)
    --- same as until
end
```
```
loop
    --- This is an infinite loop
end

while(true)
    --- This is also an infinite loop
end

until(false)
    ---- And so is this
end


do
    --- This can be considered a loop because
    --- 'break' and 'redo' can be used here, but is it?
end
```
Loops, like the conditional statements, can be used in a single line and as statement modifiers:
```
$x = 20;
say("Too much") and $x-- while($x > 10);
while($x > 10) say("Too much") and $x--;        --- Exactly the same as the previous line
```
Single-line loops and conditional can be used together. When this is done, the conditional is assumed to be nested in the loop. For example
```
--- Here's one way to find even numbers less than or equal to 20
$x = 0;
say("$x is an even number") then $x++ unless($x % 2) while($x <= 20);
while($x <= 20) unless($x % 2) say("$x is an even number") then $x++;    --- Same as above.

--- In block form, this is what is really happening
while($x <= 20)
    unless($x % 2)
        say("$x is an even number");
        $x++;
    end
end
```
To nest the loop inside the conditional, use the block form of the conditional.
```
if(COND) { while(ANOTHER-CONDITION) do_stuff(); }    --- This is really just the 'if' block contracted to one line
```