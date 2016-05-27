# Macros

Default syntax of Macros : 

```[.]macro [value0[, list of values]]```

For example : 
```
    .DAT 0, 1 ,2 ,3    ; OK
    dat 0              ; OK
    .fill 0, 10        ; OK
```

# List of Macros

## DAT
DAT puts raw data, for example : 
```
    .dat 0xDEAD, 0xBEEF
```
Would put on the output binary file, the values 0xDEAD and 0xBEEF

DAT accepts one or more values.

## FILL
FILL puts repeated raw data. Aceppts only two arguments : value and amount 
``` .fill 0xCA, 10      ; Would put 0xCA ten times on the output binary file```
Note that amount qunaty, could be an expression evaluated by DASM. This could be used to emplace data on fixed address.

## DEFINE
DEFINE or DEF allows to define a symbol with a value. Have this syntax : 
``` .def SYMBOL_NAME EXPRESSION```

For example : 
``` .def MAGIC_NUMBER 0x55AA```

Would make that every time that the DASM find the symbol "MAGIC_NUMBER", replaces it by the value 0x55AA

## asciiz
This macro works like DAT, but emplace a null character (a '0') at the end of the data

## reserve
This is an alias of FILL with 0s as value

## FLAG
Pass flags to DASM : 
* IGNORELABELCASE
* ARRANGECHUNKS
* STRICTDEFINECOMMAS

## MACRO

## OPCODE
