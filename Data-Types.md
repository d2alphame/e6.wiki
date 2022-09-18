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


```


