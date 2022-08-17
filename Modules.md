# Modules

To import modules
```
import 'mymodule';        --- Will import all public variables and subroutines in mymodule. Remember the quotes
```
Only variables and subroutines that have been declared public in the imported modules will be visible from the current module and can be accessed using the '.' notation.
```
    &mymodule.calculate_age => int $myage;
```
Being able to access public members in an imported module without using the dot notation is known as aliasing.
In order to do that, use the following form of the import statement
```
import 'Maths' as *;
say $PI;        --- No need to say $Maths.PI i.e. no need to use the dot notation
```
If there are specific variables to alias, the syntax is a bit different and there are 2 forms:
```
from 'Math' import {
    $PI as float $PIE;
    &average as sub &mean;
}
--- or
import from 'Math' {
    $PI as float $PIE;
    $average as sub &mean;
} 
--- Now $PI and $average can both be accessed as $PIE and &mean respectively.
--- All other functions in the math module would still require using the dot notation to access them.
```
To apply the above to just one variable or subroutine, the following can optionally be used
```
--- Use any of the following 3 forms
import $PI from 'Math' as float $PIE;
from 'Math' import $PI as float $PIE;
import $PI as float $PIE from 'Math';
```