# Language Reference
As previosly mentioned the assembler syntax is very close to nasm's. 
Please note that all keywords, instructions, and registers are case insensitive.

## Types
### Integers
Basm supports 64 bit integers. Integers can be decimal or hex.
The default is decimal. To declare a symbol as hex use the `0x` prefix.

```asm
    mov eax, 0x10
    mov eax, 10
```

### Floats & Doubles
Basm's support for floating-point numbers is greatly limited. As of right now
floats and doubles can only be defined in the data section using either the `dd` or `dq`
psuedoinstructions.

> [!NOTE]  
> The trailing f is not supported for 32 bit floats. Also special floating point values like Nan or Inf are currently not supported.

> [!WARNING]  
> Basm currently relies on libc to handle floating point numbers. This provides limited functionality and is why half precision and 80 bit floats are not supported. 

```
dd 1.0
dq 3.141592653589793
```

### Strings
Basm supports 2 types of strings. 

Null-terminated:

Double-quoted strings ("...") are automatically null-terminated by appending a 0x00 byte.

String literals are treated as sequences of bytes. As a result, UTF-8 and other non-ASCII encodings work without any special handling, provided the source file is saved in the desired encoding.

The following escape sequences are supported:
- '\b' -- Backspace
- '\t' -- Horizontal Tab
- '\n' -- Newline
- '\f' -- Form feed
- '\r' -- Carriage return
- '\"' -- Double quote
- '\'' -- Single quote
- '\\' -- Backslash

Single Quoted Strings:

Single-quoted strings ('...') behave the same as double-quoted strings, except that no terminating 0x00 byte is appended. They are emitted exactly as written (after processing escape sequences).


Example:
```asm
section .data
hello_world_null: db "Hello World\n" ; null-terminated suited for printf & puts
hello_world: db 'Hello World\n' ; regular byte array suited for write

section .text
    mov eax, '\n' ; Moves the value 10 into eax
```

## Symbols

Symbols start with an underscore, period, or letter and 
they may contain underscores, periods, and alphanumeric characters. Symbols may only contain ascii characters.

A symbol is defined by using a valid symbol name followed by a colon and new line if declared in the text section
```asm
my_symbol:
```

### Expressions
Basm can evaluate some basic 64 bit signed expressions. Expressions are valid anywhere a normal integer would be allowed.

The operators are listed below in order of decreasing precedence.
1. Unary `+`, `-`, `~` (`+` has no practical effect, `-` is negative sign, and `~` is 64 bit 1's complement)
2. `*`, `/`, `%` which are 64 bit signed multiply, divide, and mod respectively
3. `+`, `-` binary add and subtract
4. `<<`, `>>` Logical Shift Left and **LOGICAL** Shift Right
5. `&` bitwise and
6. `|` bitwise or
7. `^` bitwise xor

Parenthesis can also be used to increase precedence of a certain sub expression.

Basm will fold this expression into the decimal value 135.
```
mov eax, 5*5 + 150 - 10 * (5 - 1)
```

### Extern Keyword
Tells the assembler that the symbol is defined outside the current translation unit
```asm
extern my_symbol
```

### Global Keyword
Tells the assembler that the symbol should be visible outside this translation unit
```asm
global my_symbol
```

### Example
This program declares the global _start symbol which is the entry point on Linux. It then declares the label exit as extern.
Finally we have a local label that is used as a jmp target.

```asm
global _start
extern exit

exit_program:
    xor eax, eax
    call exit

_start:
    jmp exit_program
```

## Sections
Basm supports three sections .text,.bss, and .data.

### Data Section
The data section can be used to store global data. Like nasm it supports a number of 
psuedoinstructions to initialize data.


- **`db`** — 8-bit values
  Can be an integer, string, or null-terminated string.

- **`dw`** — 16-bit values
  Can be an integer.

- **`dd`** — 32-bit values
  Can be an integer or float.

- **`dq`** — 64-bit values
  Can be an integer or double.

- **`dt`** — 80-bit values
  The assembler recognizes the keyword, but 80-bit floating-point values are not yet supported.

Like nasm you can declare multiple values of the same type by seperating them with commas.
```asm
section .data
    null_string: db "Hello World\n"
    string: db 'Hello World'
    word_type: dw 10,20,0x20
    dword_type: dd 100000, 20.49, 15.10
    qword_type: dq 20.49, 1000000000
    dd 16
```

### BSS Section
The BSS section is used to hold unintialized data.

- **`resb`**  —  Reserves 1 byte

- **`resw`**  —  Reserves 2 bytes

- **`resd`**  —  Reserves 4 bytes

- **`resq`**  —  Reserves 8 bytes

- **`rest`**  —  Reserves 10 bytes

- **`resdq`** —  Reserves 16 bytes

- **`resy`**  —  Reserves 32 bytes

```asm
section .bss
    ten_bytes: resb 10
    five_words: resw 5
    four_dwords: resd 4 
```
Unlike the data section, each psuedoinstruction must be preceded by a label.
The following code would be invalid.
```asm
section .bss
    resb 10
```

### Text Section
The text section is where all the code lives. Unlike nasm, basm does not allow
data in the text section. Meaning you can't used the data section psuedoinstructions to declare data.

The text section can be declared using `section .text` or it is the default section if nothing else is specified


## Memory Addressing
Since basm only supports 64 bit mode right now. The default addressing and operand mode is 64 bit operands.

The addressing syntax is essentially identical to NASM:

    size? [rel? base + index + label]

Where:
- `size` is an optional size specifier
- `rel` indicates RIP-relative addressing defaults to abs if rel is not used
- `base` is a base register
- `index` is an index register
- `label` is a symbol or displacement

Size Specifiers:
- byte    -> m8
- word    -> m16
- dword   -> m32 
- qword   -> m64
- tword   -> m80
- dqword  -> m128
- yword   -> m256


In a lot of cases the size specifier is optional. 
Basm will infer the size based on other parameters or instruction type.
The main areas where the size specifier is not optional is when dealing with immediates.

Based on the first parameter, we can infer we need a 64 bit address
```asm
    mov rax, [rax]
```

### Examples
```asm
_main:
    lea rax, qword [ebx + r10d * 4]
    lea rsi, [rel fmt]
    lea rsi, [fmt]
    mov al, byte [fmt + 1]

section .data
    fmt: db "Hello World\n"
```

## Instruction Prefixes
Basm supports `LOCK`, `REP`, `REPE`, `REPZ`, `REPNE`, and `REPNZ` instruction prefixes for instructions that allow these prefixes.

### Example
The lock prefix ensures exclusive access to shared memory and can only be used a certain instructions that have a memory address as the destination.

```asm
lock add [label], rax
```