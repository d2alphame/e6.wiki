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

## File errors
Here's a list of errors associated with file operations
+ FILE_NON_EXISTENT: The file is non existent
+ FILE_READ_PERMISSION: No permission to read from the file
+ FILE_WRITE_PERMISSION: No permission to write to the file
+ END_OF_FILE_READ: Attempt to read past the end of the file
+ END_OF_FILE_SKIP: Attempt to skip past the end of the file
+ FILE_ERROR: Any errors related to file operations 

To handle errors in a file block, add error blocks.
```
file("my file", read):
    --- Do something after 
error END_OF_FILE_READ:
    --- Get here if we attempt to read past eof

error FILE_NON_EXISTENT:
    --- Get here if we attempt to read from a non existent file
end
```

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
    --- You've read the last byte from the file, your next attempt to read will
    --- encounter an eof.
end
```