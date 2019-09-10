# Loops (part 2)
There are different kinds of 'sub-blocks' that are associated with loops.

## The `first` block
The `first` block is executed strictly on the first iteration of the loop and on the first iteration only:
```
while(COND) {
    ...
    ...
    first {
        --- This is executed only on the first iteration of the loop
    }
    ...
    ...
}
```
## The `once` block
Just like the `first` block, `once` is also executed exactly once. However, `once` is executed at the first opportunity whereas `first` executes strictly on the first iteration. E.g:
```
while(COND) {
    ...
    ...
    once {
        --- Execute this only once i.e. at the first chance we get
    }
    ...
    ...
}
```
## The `last` block
The `last` block executes when the condition for the loop finally changes and just before the loop exits. So for a while loop for example, when the condition finally becomes false, the `last` block is executed before exiting the loop. For an `until` (or `while not`) loop, `last` is executed when the condition finally becomes true.

```
while(COND) {
    ...
    ...
}
last {
    --- COND has become false. Do this before exiting the while loop
} 
```
For `until` that would be
```
until(COND) {
    ...
    ...
}
last {
    --- COND has finally become true. Do this before exiting the until loop
}
```
The `last` blocks are never executed if the loop was never entered in the first place.
```
int $x = 10;
while($x < 5) {
    $x++;
}
last {
    say("We'll never get here because the loop never runs");
}
```
## The `skip` block
The `skip` block is executed when getting out of the loop because of a `break` statement. For example
```
while(COND) {
    ...
    ...
    break;
    ...
}
skip {
    --- 'break' comes here first
}

--- then gets out of the loop
```
So a full loop with all the blocks looks like this:
```
until(COND) {
    ...
    ...
    first {
        --- This is done strictly and only on the first iteration
    }
    ...
    ...
    once {
        --- This is also done only once but at the first chance it gets
    }
    ...
    ...
}
skip {
    --- Runs when getting out of the loop because of a 'break' statement
    --- in the main loop
}
last {
    --- For 'until' this is executed when condition finally becomes true
}
```