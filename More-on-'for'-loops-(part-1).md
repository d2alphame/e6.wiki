`for` loops are for executing a block of code a given number of times. The standard way for writing a `for` loop is:
```
    for(int $i : 0 .. 10, 5):
        --- do something
    end
```
In the above, `$i` is the counter. It starts at zero, stops at 10 and goes up in steps of 5.
So `$i` goes 0, 5, 10. The start value is 0, the stop value is 10 and the step value is 5.

If the step value is not specified, a value of 1 or -1 is assumed depending on the values of start and stop.
If start is greater than stop, the step is assumed to be -1, otherwise if stop is greater than start, then
the step value is assumed to be 1
```
    for(int $i : 50 .. 20):
        --- Here, start is greater than stop, so we assume step is -1
    end

    --- The above is exactly the same thing as saying
    for(int $i : 50 .. 20, -1):
        --- do something here
    end
```
Also
```
    for(int $i : 1 .. 6):
        --- stop is greater than start, so a step value of 1 is used
    end

    --- Is exactly the same as
    for(int $i : 1 .. 6, 1):
        --- do stuff
    end
```
It is also perfectly fine to leave out both the start and the step values. In the following
example, we specify only the stop value.
```
    for(int $i : 25):
        --- do this block 25 times
    end
```
In this case, start is assumed to be 1, and step is also assumed to be 1, hence executing the `for` loop 25 times.

## Stopping Condition
When does the `for` loop stop? When the step is a positive number then the loop stops when the counter is greater than the stop value. So also when step is a negative number, the loop stops when counter is less than the stop value. For example
```
    for(int $i : 4 .. 22, 7):
        --- block will run until $i is greater than 22
        --- we keep adding 7 to $i
    end
    --- Exit the for loop as soon as $i is greater than 22


    for(int $j : 10 .. 3, -4):
        --- block will run until $j is less than 3
        --- keep subtracting 4 from $i
    end
    --- Exit the loop as soon as $j is less than 3
```
