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