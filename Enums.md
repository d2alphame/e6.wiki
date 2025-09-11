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
Enums are zero based by default. In the above example, `%Element.Water` would be equal to 0,
`%Element.Earth` would be equal to 1, `%Element.Fire` would be equal to 2, etc. The base can
be changed to 1 as in the following example
```
enum (base = 1) %SpecialElement as uint16:
    #Blood,
    #Metal,
    #Lightning,
    #Spirit
end

%SpecialElement $elem = %SpecialElement.Metal
``` 
Now the first item in the enum will start from 1 instead of 0 (the default).
