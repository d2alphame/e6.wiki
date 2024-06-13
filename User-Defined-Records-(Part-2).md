# Record Blocks
User-defined records may contain special blocks. These blocks are:

1. String blocks: These are equivalent to `toString()` methods in Java. They are string representations of the record.
```
record %Point: 
    int $x = 0;
    int $y = 0;

    string {
        "P($x, $y)";
    }
end

$p as %Point = { 11 => .x, 13 => .y; }
say $p                --- Prints P(11, 13)
```


2. False blocks: A false block defines what it means for the record type to be 'false'. It is analogous to how 0 (for numbers) and "" (empty string, for strings) evaluate to false in boolean context. We could add a 'false' block to our previous definition of the record 'Point':
```
record %Point:
    int $x = 0;
    int $y = 0;

    string {
        "P($x, $y)";
    }

    false {
        $x == 0 && $y == 0;        --- Consider this false if $x = 0 and $y = 0
    }
end

%Point $p = { .x = 0, .y = 0 }
if($p) then
    say '$p is true';
else
    say '$p is false';            --- This will be printed
end
```