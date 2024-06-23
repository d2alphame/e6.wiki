In comma-separated lists, the whitespace after the comma is required and must be added. Examples are
```
--- Declaring multiple variables
$one, $two, $three as boolean;    --- Correct
$one,$two,$three as boolean;      --- Wrong

--- Calling a subroutine
&subroutine(int $first, bool $second, ulong $third);    --- Correct. Note the spaces after the commas
&subroutine(int $first,bool $second,ulong $third);      --- Wrong. Missing whitespace after the commas
```