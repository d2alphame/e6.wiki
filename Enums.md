# Enumerations
E6 supports enumerations (or enum) like in other languages. Below is how to use them:
```
--- The enums. Here the enums are byte-wide (each item is an 8-bit unsigned integer)
enum %Element as byte:
    #Water,
    #Earth,
    #Fire,
    #Air
end

%Element $element;
$element = %Element.Water;
```
