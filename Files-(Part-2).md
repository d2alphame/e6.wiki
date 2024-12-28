Since the `file` block is actually a loop, `first`, `once`, `break`, `redo`, `broke`, and `last` are available.
```
file("filename", read):
    first { 
        buffer[80k] $buffer ; fill $buffer;    --- This would be done only on the first iteration
    }
    $x as int8 = read int;
    redo if $x < 10 else $x++ ;
end
```
In the previous example, the buffer is filled with the first 80k bytes from the file.
Those bytes will be the content of the buffer for the duration of the loop. The buffer is filled on the first iteration of the loop.

The following is what a full `file` block might look like.
```
file("filename", read):
    --- Do some stuff
    first { 
        --- Do something on the first iteration
    }

    once {
        --- This block will be done only once
    }
broke:
    --- You'll get here when exiting the block because of a `break`
last:
    --- You've read the last byte from the file, you next attempt to read will
    --- encounter an eof.
end
```