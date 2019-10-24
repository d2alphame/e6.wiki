# Loops (part 3)
The `while`, the `until` and the `loop` loops all have `do` versions
```
do {
    --- do something
} while(COND);

do {
    --- do something
} until(COND);

do {
    --- do something
} loop;
```
In all of the above cases, the block is executed at least once.
This version of looping blocks does not use `last` and `skip`.

## The simple block
The simple block is just a block of code delimited by braces.
```
{
    ...
       --- 'break' and 'redo' both work in this block.
    ...
}
```
So, one way to avoid the type of nested 'if' blocks below
```
if($a) {
    ...
    ...
    if($b) {
        ...
        ...
        if($c) {
            ...
            ...
            if($d) {
                ...
                ...
            }
        }
    }
}
```
Is to use the simple block this way:
```
{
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
}
```