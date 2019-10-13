# Subroutines (part 2)

e6 supports named parameters. Suppose there's a subroutine defined as:
```
    sub my_routine($param-1 as int, $param-2 as int, $param-3 as string) {
        ...
    }
```
The subroutine can be called with named parameters thus:
```
    my_routine($param-3 := "Jon Snow", $param-1 := -5, $param-2 := 42);
```
Or in postfix form
```
    ($param-3 := "Jon Snow", $param-1 := -5, $param-2 := 42) -> my_routine
```
The infix form does not support named parameters
```
    $name := "Jon Snow" my_sub: $age := 40    --- Named parameters cannot be used with infix form
    "Jon Snow" my_sub: 40    --- Correct. Infix form.
```
Note that to use the infix notation, the called subroutine must take exactly 2 parameters.