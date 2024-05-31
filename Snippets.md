# About snippets

Snippets are parts of the code that you can come back to later. The snippets can be called (like functions in other programming languages). They are basically glorified label + goto.
```
snippet $my_snippet = do:
    --- A snippet is just a part of your code you want to be able to come back to later
    $is_snippet as bool = true;
    say "This is just some code";
end

--- Do some other stuff
say "I am outside the snippet";

@$my_snippet;       --- Call the snippet here
say "The snippet has returned";    --- Execution continues here after the snippet returns (like a function)
```