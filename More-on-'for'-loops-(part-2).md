A full-fledged `for` loop is written as in this example:
```
    for(int $i : 5 .. 12, 3) {
        --- do stuff here
    }
```
The step value (3 in this case) can be removed.
```
    for(int $i : 5 .. 12) {
        --- step is 1 by default, here
    }
```
The start value can also be removed. So the following, too, is legal
```
    for(int $i : 12) {
        --- Here the loop will start from 1 and go up to 12
    }
```
And finally the counter declaration can be removed. This means a `for` loop can be reduced to
```
    for(12) {
        --- This is also legal
    }
```
The current value of the counter can then be retrieved from the automatic variable `i` (that's 'i' without the sigil). So one way to print 1 to 4 is:
```
    for(4) {
        print i;    --- Notice there's no '$' sigil here
    }
```
