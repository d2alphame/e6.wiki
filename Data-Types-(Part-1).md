# E6 Data Types

### The flags data type
Flags are unsigned integers that are operated on at the bit level. Flags are 16 bits by default. The following example declares a flags variable
```

flags $system:
    #OVERHEATING,
    #RESULT_NEGATIVE,
    #HEADLESS_SYSTEM
end

--- To set a flag
set $system:OVERHEATING;

--- To reset or clear a flag
clear $system:HEADLESS_SYSTEM;

--- To complement a flag (i.e. set it if it's clear or clear it if it's set)
toggle $system:RESULT_NEGATIVE;

--- Flags can also be used to check conditions in if, unless, while, and until loops
if(test $system:OVERHEATING):
   --- do something here if the system is overheating. i.e. the flag is set
else:
   --- do something else if the system is not overheating. i.e. the flag is cleared
end

until(test $system:OVERHEATING):
    --- Do something until the system begins to overheat
end
```

Flags are 16 bits by default. Use `flags8`, `flags16`, `flags32` and `flags64` for
8 bit, 16 bit, 32 bit, and 64 bit flags respectively.

### Characters
- char8: 8-bit characters e.g. UTF-8
- char16: 16-bit characters e.g. UTF-16
- char32: 32-bit characters e.g. UTF-32  
Character literals are surrounded by backticks.
```
$my-character as char8 = `A`;
char16 $another_character = `B`;
```

### 8 Bit Integers
The 8-bit integers are byte, sbyte, int8, and uint8.
- byte: Unsigned 8-bit integer
- sbyte: Signed 8-bit integer
- int8: Signed 8-bit integer
- uint8: Unsigned 8-bit integer

### 16 Bit Integers
The 16-bit integers are word, sword, int16, uint16, ushort
- word: Unsigned 16-bit integer
- sword: Signed 16-bit integer
- int16: Signed 16-bit integer
- uint16: Unsigned 16-bit integer
- short: Signed 16-bit integer
- ushort: Unsigned 16-bit integer

### 32 Bit Integers
The 32-bit integers are dword, sdword, int32, uint32, int, uint, integer
- dword: Unsigned 32-bit integer
- sdword: Signed 32-bit integer
- int32: Signed 32-bit integer
- uint32: Unsigned 32-bit integer
- int: Signed 32-bit integer
- uint: Unsigned 32-bit integer
- integer: Unsigned 32-bit integer

### 64 Bit Integers
The 64 bit integers are qword, sqword, int64, uint64, long, ulong
- qword: Unsigned 64 bit integer
- sqword: Signed 64 bit integer
- int64: Signed 64 bit integer
- uint64: Unsigned 64 bit integer
- long: Signed 64 bit integer
- ulong: Unsigned 64 bit integer