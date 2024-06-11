# Conditional Statements
The conditional statements are `if`, `if not` and `unless`. `if not` and `unless` are exactly the same thing.

## Single Line Conditional Statements
A three part conditionals statement can be used in any of the following forms:
```
--- COND is evaluated and if its true, 'IFTRUE' is executed, otherwise
--- 'IFFALSE' is executed
if($x < 18) say "Too young" else say "Old enough";    --- COND IFTRUE IFFALSE
```
There are other forms that this can take
```
unless($x < 18) say "Old enough" else say "Too young";    --- COND IFFALSE IFTRUE 
say "Old enough" unless($x < 18) else say "Too young";    --- IFFALSE COND IFTRUE
say "Too young" if($x < 18) else say "Old enough";        --- IFTRUE COND IFFALSE
```

Note that the `else` parts are optional. So the following are perfectly legal:
```
--- The following are exactly the same thing
if($x == 10) say "Got 10";
say "Got 10" if($x == 10);
```
These are also legal
```
unless($x % 2 == 0) say "Odd number";
say "Odd number" unless($x % 2 == 0);
```
`unless` is the same as `if not`, so the above could have been written as
```
if not($x % 2 == 0) say "Odd number";
```
and
```
say  "Odd number" if not($x % 2 == 0);
```
respectively.

When you have to use an `if` block (because you'll one day have to), that is available too.
```
if($a >= $b):
    say "$a is greater than or equal to $b";
end
```
