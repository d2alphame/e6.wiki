# Conditional Statements
The conditional statements are `if`, `if not` and `unless`. `if not` and `unless` are exactly the same thing.

## Single Line Conditional Statements
A three part conditionals statement can be used in any of the following forms:
```
--- COND is evaluated and if its true, 'IFTRUE' is executed, otherwise
--- 'IFFALSE' is executed

COND IFTRUE IFFALSE;        --- E.g. if($x < 18) say "Too young" else say "Old enough"
```
The positions of the 3 parts, can be changed leading to 6 possible permutations. The other
5 possibilities are:
```
COND IFFALSE IFTRUE        --- E.g. unless($x < 18) say "Old enough" else say "Too young"
IFFALSE COND IFTRUE        --- E.g. say "Old enough" unless($x < 18) else say "Too young"
IFTRUE COND IFFALSE        --- E.g. say "Too young" if($x < 18) else say "Old enough"
IFTRUE IFFALSE COND        --- E.g. say "Too young" else say "Old enough" if($x < 18)
IFFALSE IFTRUE COND        --- E.g. say "Old enough" else say "Too young" unless($x < 18)
```
Once again, feel free to knock yourself out.

Note that the `else` parts of the conditions are optional. So the following are perfectly legal:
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
if($a >= $b) {
    say "$a is greater than or equal to $b";
}
```
