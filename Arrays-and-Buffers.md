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