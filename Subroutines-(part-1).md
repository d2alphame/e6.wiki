# Subroutines
A subroutine (shortened sub) is defined with the keyword `sub`:
```
sub fibonacci() {
    --- Define the body of the sub here
}
```
A sub may take parameters
```
sub fibonacci($x as int) {
    --- Do some stuff
}
```
There are 3 ways to call a sub; The first is the standard way (or the prefix form)
```
fibonacci(7);
```
The second is the postfix form:
```
7 -> fibonacci
```
The third is the infix form:
```
$x mysub: 5
```
Here's a subroutine that defines the factorial function:
```
sub factorial(int $n) {
    return 1 if($n in [0,1]);
    $fac as int = 1;
    $fac *= --$n while($n);
    $fac;
}
```
The sub can then be called in the follow ways:
```
    factorial(8)        --- Call the subroutine passing the value 8 as parameter
    8 -> factorial        --- Same thing, but in post-fix form
```
If the sub takes 2 parameters the infix form can be used:
```
    12 max: 8        --- Call the sub 'max' with 12 as the first parameter and 8 as the second
```
Calls to subroutines can be chained, much like unix pipelines, using `%`.
```
    % subroutine_a, subroutine_b, subroutine_c
```
Here, subroutine_a is called and its output is passed as input to subroutine_b whose output is then passed as input to subroutine_c. The first subroutine (subroutine_a) can take a parameter. So this can be done:
```
   % $param -> subroutine_a, subroutine_b, subroutine_c => $result
```