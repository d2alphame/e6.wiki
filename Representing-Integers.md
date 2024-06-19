E6 has various ways of representing integers. They can be represented in 3 radices - 10, 16, and 2.
Use the `b` prefix to write a number in binary and the `x` prefix to write in hexadecimal.
```
int $x = 5;            --- This is in radix 10 or decimal. The one everyone is familiar with
int $y = b101;        --- This is in radix 2 or binary. The one computers are familiar with
int $z = xb16a55;     --- This is in radix 16 or hexadecimal. The one geeks are familiar with
```
It should be noted that lowercase characters are not allowed in base 16 numbers.
```
$a as long = x600DB00B5;    --- Correct
$b as long = x600db00b5;    --- Wrong
```

## The comma separator
Integers (and the integer part of floating point numbers) can have comma separators.
In decimal, they are separated in triplets, in binary, they're separated in quartets, and in hexadecimal, they're separated in doublets. 
For example
```
int $x = 4,096;      --- In decimal
int $y = b1,0000,0000,0000;    --- The same number but in binary
int $z = x10,00;    --- The same number, but in hexadecimal
```
It should be noted that the comma separator isn't necessary but it helps with readability.  

## Power suffixes

The suffixes 'K', 'M', 'B', and 'T' can be used to multiply numbers by powers of 1000. While 'k', 'm', 'g', and 't'
can be used to multiply numbers by powers of 1024.
```
int $a = 3K;   --- This is the same as int $a = 3000
int $y = 64k;  --- This is the same as int $y = 65536
```
Observe that 'K', is different from 'k', 'M', is different from 'm', and 'T' is different from 't'.
```
int $p = 8K     --- This is 8000
int $q = 8k     --- This is 8192
```