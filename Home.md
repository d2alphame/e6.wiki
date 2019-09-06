# e6
e6 is a modular programming language that borrows heavily from perl (and a number of other languages too). It, like perl, uses sigils but it has only one sigil - the dollar sign ($).

## The Basics
The way to write a comment is using 3 dashes (---) followed by a space. The comments run on to the end of the line.
```
--- This is a comment. It is a one line comment
```
There are 2 ways to declare a variable. The first is:
```
int $x;
```
The second is:
```
$x as int;
```
There are also 2 ways to do assignments too. The first uses the assignment operator:
```
$x = 25;
```
The second uses the move operator:
```
24 => $x;
```
Note that the statements end with a semi-colon.
Declaration and assignment can also be done together:
```
--- These 4 statements really do exactly the same thing. 
--- Declare an integer $y and assign the value 5 to it.
--- Use whichever one tickles your fancy
int $y = 5;
$y as int = 5;
5 => int $y;
5 => $y as int;
```
Multiple variables can also be declared at once.
```
$a, $b, $c as string;        --- Declare $a, $b and $c as strings
bool $d, $e, $f;             --- Declare $d, $e and $f as booleans
```
Just as with declaration, multiple assignments can also be done at once
```
--- The following 2 lines are exactly the same thing
$first, $second, $third = 15;
15 => $first, $second, $third;
```
Multiple declare-and-assign can also be done. The following lines do exactly the same thing; They declare 3
variables $first, $second and $third as integers and assign the value 5 them.
```
int $first, $second, $third = 5;
5 => int $first, $second, $third;
$first, $second, $third as int = 5;
5 => $first, $second $third as int;
```
Again you can use whichever one tickles your fancy.