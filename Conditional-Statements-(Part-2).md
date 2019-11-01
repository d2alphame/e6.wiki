The `switch` statement is used to select one of multiple alternatives. It behaves like a set of `if-else` statements. A fully-featured switch statement looks like this; (Note that switches do not fall through)
```
string $grade =
    switch($score, >=) {
        80: { "A"; }
        70: { "B"; }
        60: { "C"; }
        50: { "D"; }
        40: { "E"; }
        default: { "F"; }
    }
```
The `switch` statement in the above code returns "A" if score is >= 80, otherwise it returns "B" if score is >= 70, and so on. For any other score below 40, it returns "F".
Any boolean operator may replace the `>=` in the switch statement in the example and it is also optional. When it is missing `==` is assumed.