# Files
In e6, files are opened asynchronously.

## Opening files
The standard way to open and read from files is by using a `file` block. For example:
```
file("name-of-file", read):
    --- Do stuff
end
```
Specify the file name as well as the mode to open the file in. 