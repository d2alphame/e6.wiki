# Subroutines (part 2)

e6 supports named parameters. Suppose there's a subroutine defined as:
```
    sub &my_routine($param-1 as int, $param-2 as int, $param-3 as string)
        ...
    end
```
The subroutine can be called with named parameters thus:
```
    &my_routine($param-3 := "Jon Snow", $param-1 := -5, $param-2 := 42);
```
Named parameters cannot be used with the infix and postfix forms of subroutine calls. Remember when calling subroutines in prefix form,
it should take exactly one parameter. Subroutines which take exactly 2 parameters can also use the infix form, with the first parameter
on the left and the second parameter on the right. 