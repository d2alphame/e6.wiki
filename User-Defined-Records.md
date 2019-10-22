# User-defined records
User-defined records are like `structs` in C. They are basically composite data types. User-defined records are defined thus:
```
    --- An example of a user-defined record. It defines a record called 'Point'
    record Point {
        $x as int;
        $y as int;
    }
```
The fields in the record can be accessed using the dot notation.
```
    Point $p;            --- Or $p as Point
    $p.x = 10;
    $p.y = 15;

    --- Better still, the last 2 lines could have been written as '$p = #{ .x = 10, .y = 15 }'


    int $x-coord = $p.x;
    int $y-coord = $p.y;

    --- Or to declare and assign
    $p as Point = #{ .x = 10, .y = 15 };
```
The fields in a record can be initialized. When declared, the initialized fields will take on their initial values.
```
    record Point {
        $x as int = 0;
        $y as int = 0;
    }
```



