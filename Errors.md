# Handling errors

Error handling in e6 is much unsophisticated. Use `try` to execute a block of code and catch the errors with a number of `on ERROR_CODE` blocks. Use `resume` to continue execution after the line where the error had occurred, `retry` to redo the try block, `continue` to continue execution after the try block.
```
try:
    say "I am in a try block";
    int $x = 5/0;
    say "Continue here anyway";
on DIVISION_BY_ZERO:
    $x = #xFFFFFFFF;
    resume;
end
```

Use `throw` to throw an error;
```
if($y < 4):
    throw:
        err #xbadc0de;
        msg "Something mean happened";
    end
end
```

## List of errors
+ FILE_NON_EXISTENT            --- Attempt to open a file that doesn't exist
+ FILE_READ_PERMISSION         --- No permission to read from the file
+ FILE_WRITE_PERMISSION        --- No permission to write to the file
+ END_OF_FILE_READ             --- Attempt to read past the end of the file
+ END_OF_FILE_SKIP             --- Attempt to skip past the end of the file
+ DIVISION_BY_ZERO             --- Division by 0 error
+ ARRAY_INDEX_OUT_OF_BOUNDS    --- Attempt to access beyond the maximum index of an array
+ BUFFER_READ_OVERFLOW         --- Attempt to read past the end of the buffer
+ BUFFER_WRITE_OVERFLOW        --- Attempt to write pass the end of the buffer
