# E6 Data Types

### The flags data type
Flags are unsigned integers that are operated on at the bit level. Flags are 16 bits by default. The following example declares a flags variable
```

flags $system [
    #OVERHEATING,
    #RESULT_NEGATIVE,
    #HEADLESS_SYSTEM
]

--- To set a flag
set $system.OVERHEATING;

--- To reset or clear a flag
reset $system.HEADLESS_SYSTEM

--- To complement a flag (i.e. set it if it's clear or clear it if it's set)
toggle $system.RESULT_NEGATIVE

--- To test a flag
test($system.HEADLESS)
    is set {
        --- Do this if the flag is set
    }
    is clear {
        --- Do this if the flag is clear
    }
end
```


