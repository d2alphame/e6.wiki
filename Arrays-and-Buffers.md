# About Arrays and Buffers

## Buffers
A buffer is a raw block of memory. When a variable is declared as a buffer, an appropriately sized block of memory is assigned. For example:
```
$some-buffer as buffer[4,096] --- You get a raw block of memory that is 4,096 bytes in size.
```
The block of memory you get is zeroed out.

Associated with each buffer is a `read pointer` and a `write pointer` both of which start at 0. On each read, the read pointer is automatically incremented by the amount read. This also applies to the write pointer for writes - it auto-increments by the amount written on every write. Use `read` to read from the buffer and `write` to write to the buffer.
```
$some-variable = read $some-buffer;
write $some_buffer, 34565467L;
```

Another way to read/write buffers is to do it in a block setting the buffer as the context. In such a block, reads and writes don't need to specify the buffer. E.g.
```
handle $some-buffer:
  $x = read;
  write $y;
  --- Etc
end
```

Notice that in the block, `read` and `write` don't need to specify the buffer.

### Handling Buffers
Use `handle` to handle a buffer. E6 provides the facility to precisely manipulate the byte content of a block of memory. When in a `handle $buffer` block, it might be best to imagine that you're programming in a different language that is just related to e6.

The following example shows how to write to and manipulate a buffer.
```
handle $buffer:
    init 255;                         --- Initialize each byte in the buffer to 255 (or 0xFF)
    bytes xAB, xCD, 255, b1000,1101;  --- Bytes can be specified in hex, decimal, or binary
    "Some string";                    --- Strings can be specified in double quotes            
    floats 3.14f, 2.7f;               --- Floating point numbers can be specified with an 'f' suffix
    doubles 8.19;                     --- Double precision floating point numbers
    $a_var;                           --- You write variables to the buffer
    $my_array;                        --- Even if the variable is an array. It's content will be written to the buffer
    int32 42;                         --- Int32 is a 32-bit signed integer
    utf16 "Some more string";         --- UTF-16 encoded string
    file("a_binary_file.bin");        --- File content can be included
    $var;                             --- Writes the value of a variable to the buffer
    qwords 76548765q, 12345654321q;   --- Write 64-bit signed integers to the buffer
    repeat(10):                       --- Similar to a for loop, but use `repeat` inside the buffer handle instead of `for`
        uint32s b1001,1100;           --- Write 32-bit unsigned integers to the buffer
    end
    uint $remainder = rem;            --- rem gets the number of bytes remaining in the buffer
    written => $used;                 --- Get the number of bytes written to the buffer               
end
```
