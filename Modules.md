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
say $PI;        --- No need to say $Maths.PI i.e. no need to use the dot notation
```
If there are specific variables to not use the dot notation on, the syntax is a bit different:
```
from 'Math' import {
    $PI as $PIE;
    &average as &mean;
}
--- Now both $PI and $average can both be accessed as $PIE and &mean respectively.
--- All other functions in the math module would still require using the dot notation
```
