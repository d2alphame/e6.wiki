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

## Contracts
A subroutine may have contracts. Contracts define the parameters a subroutine may take, the outputs it produces, and the conditions the meet. Use the `in` block to define input parameters and the conditions they must meet. Use the `out` block to define outputs and the conditions they will meet.
```
    &my_routine():
        in {
             $first as boolean;     --- This parameter must be a boolean
             uint8 $second: _ > 50 && _ & 1;   --- This parameter must be greater than 50 and be an odd number
         }
        out {
             int $x: _ < x10,00;    --- This output will be less than 4096
             $another as string: matches '[a-z]+@[a-z]+\.com'  --- The second output will match this pattern
        }
        start:
            --- Do some things
    end
```