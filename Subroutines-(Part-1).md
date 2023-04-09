# Subroutines
A subroutine (shortened sub) is defined with the keyword `sub`:
```
sub &fibonacci()
    --- Define the body of the sub here
end
```
A sub may take parameters
```
sub &fibonacci($x as int)
    --- Do some stuff
end
```
There are 3 ways to call a sub; The first is the standard way (or the prefix form)
```
&fibonacci(7);    --- Don't forget the ampersand. This must be added when calling the subroutine
```
The second is the postfix form:
```
7 &fibonacci;    --- This can be used if the subroutine takes only one parameter
```
The third is the infix form:
```
$x &mysub 5;    --- And this can be used with subroutines that take exactly 2 parameters
```
Note that the prefix form can be used no matter the number of parameters the subroutine takes.
The parentheses are also optional but may be necessary when there's need to clear ambiguities.
The infix and postfix forms don't need parenthesis.
Here's a subroutine that defines the factorial function:
```
sub &factorial(int $n) {
    return 1 if($n in [0,1]);
    $fac as int = 1;
    $fac *= --$n while($n);
    $fac;
end
```
The sub can then be called in the follow ways:
```
    &factorial(8)        --- Call the subroutine passing the value 8 as parameter
    8 &factorial        --- Same thing, but in post-fix form. We can do this since it takes only one parameter
```
If the sub takes 2 parameters the infix form can be used:
```
    12 &max 8        --- Call the sub 'max' with 12 as the first parameter and 8 as the second
```