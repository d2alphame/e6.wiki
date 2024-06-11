A full-fledged `for` loop is written as in this example:
```
    for(int $i : 5 .. 12, 3):
        --- do stuff here
    end
```
The step value (3 in this case) can be removed.
```
    for(int $i : 5 .. 12):
        --- step is 1 by default, here
    end
```
The start value can also be removed. So the following, too, is legal
```
    for(int $i : 12):
        --- Here the loop will start from 1 and go up to 12
    end
```
And finally the counter declaration can be removed. This means a `for` loop can be reduced to
```
    for(12):
        --- This is also legal
    end
```
The current value of the counter can then be retrieved from the automatic variable `i` (that's 'i' without the sigil). So one way to print 1 to 4 is:
```
    for(4):
        print i;    --- Notice there's no '$' sigil here
    end
```
There are 2 other automatic variables that are used as `for` loop counters. They are `j` and `k`. These variables are used when nesting. A 20 x 20 multiplication table can be generated like this:
```
    for(20):
        for(20):
            print i * j;
        end
        say "";
    end
```
In the above example, `i` is the counter for the outer loop and `j` is the counter for the inner loop. One more `for` loop can be nested in there without declaring the counter. This would use `k` as the counter.
```
    for(20):
        --- This outer loop uses i as its counter

        for(35):
            --- This inner loop uses j

            for(5):
                --- This innermost loop will use k as its counter
            end
        end
    end
```
Note that these automatic variables do not use sigils (i.e. the dollar ($) sign).