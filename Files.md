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