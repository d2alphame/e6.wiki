# Files
In e6, files are opened asynchronously. The standard way to open files is by using a `file` block. For example:
```
file("name-of-file", read):
    --- Do stuff
end
```
There are 3 possible modes a file can be opened in.
+ read: for reading from a file
+ write: for writing to a file
+ append: for appending to a file

It should be noted that the file block is a loop. It loops until `eof` (end of file) is encountered.

## Reading from files
To read from a file, open it in read mode. In all cases, the read pointer is advanced by the number of bytes read.
```
file("my_file", read):
    $x as integer = get integer;    --- Reads the next 4 bytes as an integer into $x
    long $y = get long;             --- Reads the next 8 bytes as a signed 64-bits integer into $y
    char $z;
    get char => $z;                 --- Reads the next byte as a character into $z
end
```
Besides `get`, other operators for a read mode file block are `skip`, `fill`, `rem`, and `read` (past tense of read):
```
file("a_file", read):
    skip dword 3;                 --- skip over the next 3 double words (a dword is 4 bytes)
    skip 5;                       --- skip over the next 5 bytes
    skip;                         --- skip over 1 byte. The same thing as skip byte 1
    $my_buffer as buffer[64k];    --- A 65536 byte buffer
    fill $my_buffer;              --- Fill up a buffer from the file
    uint64 $what-is-left = rem    --- rem gives the number of bytes remaining to be read from the file
    read => ulong $what-is-read   --- read gives the total number of bytes that have been read from the file
end
```

## Writing to files
Files can be opened in write mode. If the file doesn't exist, it is created.
```
file("another_file.ext", write):    --- Open a file in write mode
    byte $a;
    $a = 15;
    put $a;                         --- Write $a to a file
    flush $my-buffer;               --- Write the bytes of the buffer to a file
end
```