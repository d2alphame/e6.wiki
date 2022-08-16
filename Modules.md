# Modules

To import modules
```
import 'mymodule';        --- Will import all public variables and subroutines in mymodule. Remember the quotes
```
Only variables and subroutines that have been declared public in the imported modules will be visible from the current module and can be accessed using the '.' notation.
```
    &mymodule.calculate_age => int $myage;
```
If you don't want to use the '.' notation, however, the import statement could be used this way:
```
import 'Maths' as *;
say $PI;        --- No need to say $Maths.PI
```
