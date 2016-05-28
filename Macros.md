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

## ORG

ORG macro indicates to DASM that the next instructions/data would be at the address indicated by ORG (ORiGin). For example : 

```
        org 0x100
myvar:  .reserve 1
```

Would define a label at address 0x100 called "myvar"

Note that ORG only changes the _logical_ address of symbols/labels. For example : 

```
        org 0
        .dat 0xDEAD

        org 0x100
        .dat 0xBEEF
```
Would result on a output binary file that contains 0xDEAD, 0xBEEF, without any 0's filling/pading the 0xBEEF. DASM can emplace it (like one could expect), if the flag ARRANGECHUNKS is enabled.

## FILL
FILL puts repeated raw data. Accepts only two arguments : value and amount 
``` .fill 0xCA, 10      ; Would put 0xCA ten times on the output binary file```
Note that amount quantity, could be an expression evaluated by DASM. This could be used to pad data.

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

## ret
This is an alias to ``` SET PC, POP```

## FLAG
Pass/enables flags to DASM : 
* IGNORELABELCASE -> DASM would ignore case on lables/symbols
* ARRANGECHUNKS -> DASM would emplace code/data at absolute address indicated by ORG macro
* STRICTDEFINECOMMAS -> ???

## MACRO
Syntax : ``` .MACRO symbol = [a-bA-B-0-9]* ```
Defines a inline macro, that can accept an parameter.

## OPCODE
