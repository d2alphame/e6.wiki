# Scope
Variables declared at module level are private to the module and cannot be accessed outside it.
```
$module-variable as integer;    --- A variable at module level

sub &subroutine()
    int $subvar = $module-variable;    --- Code at subroutine level can read the module variable
    $module-variable = 23;             --- This will cause an error. Code at subroutine level cannot write to module variable
end
```
The default visibility for module level variables is private. Which means it visible only within the module but not outside it.


# E6 scopes
Subroutines and variables can be declared as `private`, `public` or `global`.  
- **Private**: These are variables and subroutines that are accessible only within the module. This is the default.  
- **Public**: These are variables and subroutines that are accessible within the module and the package.  
- **Global**: These are variables that are accessible outside of the module and the package.

It should be noted that all module level variables are constants and cannot be changed.