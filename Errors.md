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