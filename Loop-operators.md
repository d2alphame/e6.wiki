# Loop Operators
The loop operators are `next` which goes to the next iteration of a loop, `break` which gets out of a loop, and `redo` which goes back to the start of the loop without checking the condition again.
Here's a very simple example that prints even numbers between 1 and 20:
```
for ($x = 1..20):
    next if($x % 2 == 1);        --- 'next' goes to the next iteration of the loop
    say $x;
end
```
An example that uses `break`; get the first value in an array greater than 10:
```
for($x = $my-array):
    if($x > 10) break;
end
say $x;
```
Note that e6 internally declares loop counters as integers.
### TODO: Find example for `redo`
