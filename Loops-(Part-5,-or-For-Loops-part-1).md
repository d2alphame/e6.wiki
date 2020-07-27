# For-Loops
`for` loops are for executing a block of code a given number of times. The standard way for writing a `for` loop is:
```
    for(int $i : 0 .. 10, 5) {
        --- do something
    }
```
In the above, `$i` is the counter. It starts at zero, stops at 10 and goes up in steps of 5.
So `$i` goes 0, 5, 10. The start value is 0, the stop value is 10 and the step value is 5.

If the step value is not specified, a value of 1 or -1 is assumed depending on the values of start and stop.
If start is greater than stop, the step is assumed to be -1, otherwise if stop is greater than start, then
the step value is assumed to be 1
```
    for(int $i : 50 .. 20) {
        --- Here, start is greater than stop, so we assume step is -1
    }

    --- The above is exactly the same thing as saying
    for(int $i : 50 .. 20, -1) {
        --- do something here
    }
```
Also
```
    for(int $i : 1 .. 6) {
        --- stop is greater than start, so a step value of 1 is used
    }

    --- Is exactly the same as
    for(int $i : 1 .. 6, 1) {
        --- do stuff
    }
```
It is also perfectly fine to leave out both the start and the step values. In the following
example, we specify only the stop value.
```
    for(int $i : 25) {
        --- do this block 25 times
    }
```
In the above example, start is assumed to be 1, and stop is also assumed to be 1, hence executing the for loop 25 times.
