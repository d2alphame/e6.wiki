# Tagging Variables

Use the hash (`#`) symbol to tag a variable and then use the variable sigil `$` alone to refer to the tagged variable.
```
if(#$this_ridiculously_long_variable_name > 5):    --- Note that we tag a variable with #
    $ += 7;    --- The '$' here refers to the tagged variable
end
```

Variables can be tagged in block headers such as `while`, `until`, `while not`, `if`, `unless`, and `if not`.
```
while(#$my-var):
    $-- ;
end

```

