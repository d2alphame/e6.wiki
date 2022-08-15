# Blocks
In e6, blocks are delimited not by braces but by the keyword `end`. For example, the while block is written
```
while($x < 5)
    --- Do stuff
end
```
Blocks can also be nested
```
for($an-array)
    if($n)
        say $n;
    end
end
```
Let's nest further
```
for($my-var)
    if($x in [9, 7])
        while($y < 19)
            --- do something amazing here
        end
    end
end
```
It should be noticed that all statements end with a semi colon (;).