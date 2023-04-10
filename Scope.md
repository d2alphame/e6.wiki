# Scope
Variables declared at module level are private to the module and cannot be accessed outside it.
```
$variable as integer;    --- A variable at module level

$variable = 15;          --- Code at the module level can write to the variable


sub &subroutine()
    int $subvar = $variable;    --- Code at subroutine level can read the module variable
    $variable = 23;             --- This will cause an error. Code at subroutine level cannot write to module variable
end
```
The default visibility for module level variables is private. Which means it visible only within the module but not outside it.

