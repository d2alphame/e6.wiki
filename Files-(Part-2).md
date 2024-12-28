Since the `file` block is actually a loop, `first`, `once`, `break`, `next`, `redo`, `broke`, and `last` are available.
```
file("filename", read):
    first { 
        buffer[80k] $buffer ; fill $buffer;    --- This would be done only on the first iteration
    }
    $x as int8 = read int;
    next if $x < 10 else $x++ ;
end
```
In the previous example, the buffer is filled with the first 80k bytes from the file.
Those bytes will be the content of the buffer for the duration of the loop. The buffer is filled on the first iteration of the loop.
