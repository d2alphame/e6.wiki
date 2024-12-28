# Loops (part 3)
The `while`, the `until` and the `loop` loops all have `do` versions
```
do:
    --- do something
loop while(COND);        --- Don't forget the semi-colon

do:
    --- do something
loop until(COND);

do:
    --- do something
loop;
```
In all of the above cases, the block is executed at least once.
This version of looping blocks does not use `last` and `broke`.

## The simple block
The simple block is just a block of code.
```
do:
    ...
       --- 'break' and 'redo' both work in this block.
       --- 'first' and 'once' can also be used here.
    ...
end

--- 'broke' and 'last' cannot be used with do blocks
```
So, one way to avoid the type of nested 'if' blocks below
```
if($a):
    ...
    ...
    if($b):
        ...
        ...
        if($c):
            ...
            ...
            if($d):
                ...
                ...
            end
        end
    end
end
```
Is to use the simple block this way:
```
do:
    unless($a) break;
    ...
    ...
    unless($b) break;
    ...
    ...
    unless($c) break;
    ...
    ...
    unless($d) break;
    ...
    ...
end
```