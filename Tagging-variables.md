# Tagging Variables

Use the hash (`#`) symbol to tag variable and then use the variable sigil `$`, alone to refer to the tagged variable.
```
if(#$this_ridiculously_long_variable_name > 5):    --- Note that we tag a variable with #
    $ += 7;    --- The '$' here refers to the tagged variable
end
```

