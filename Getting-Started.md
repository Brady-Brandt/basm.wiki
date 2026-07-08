## Installation
A C compiler, preferably gcc or clang, along with Make is needed to build Basm

1. Clone the Repo
```sh
git clone https://github.com/Brady-Brandt/basm.git
```
2. Make the bin folder
```sh
mkdir bin
```
3. Build the project
```sh
make
```

## Usage
```sh
bin/basm -f (elf | win | macho) input.asm -o output.o
```

### Arguments
- `-f` flag is required and used to determine the object file type
  - `elf` — ELF object format (Linux / Unix-like systems)
  - `win` — Windows COFF object format
  - `macho` — Mach-O object format (macOS)
- `-o` flag is optional and is used to specify output file name

### Example
```sh
bin/basm -f elf input.asm -o test.o
```

Assembles input.asm to an elf object file

### Notes
- All formats generate object files, not final executables. A linker is required to produce a runnable binary.
- All formats are 64 bit object files
- Elf format is the most tested as most development is done on Linux

### Linking on Linux
If your assembly code doesn't depend on any shared objects, linking is pretty straightforward.
```sh
ld test.o -o test
```

If your assembly does depend on shared objects, then a dynamic loader is needed.
```sh
ld test.o -o test -dynamic-linker /lib64/ld-linux-x86-64.so.2 -lc
```

This dynamically links test.o with libc.links dynamically links test.o with libc.

### Linking on MacOs
On MacOs it seems every executable must be linked with libSystem so the following command is needed.
```zsh
ld input.o -o output -lSystem -syslibroot $(xcrun --show-sdk-path)
```

- `-lSystem` tells the linker to link with libSystem
- `-syslibroot $(xcrun --show-sdk-path)` tells the linker to search the sdk-path for libSystem

> [!NOTE]  
> I am not sure that this is required, but this is the only thing I could get to work.
> If all else fails you can run
> ```zsh
> clang test.o -o test
>```


## Hello World Linux
### Freestanding
```asm
; Syscall Hello World Linux
; 32 bit registers are used when possible
; to reduce the program size
global _start

_start:
    ; write syscall
    ; syscall number -> rax -> 1
    ; arg0           -> rdi -> file descriptor
    ; arg1           -> rsi -> buffer
    ; arg2           -> rdx -> count
    mov edi, 1       ; STDOUT
    lea rsi, [hello] ; string
    mov edx, 13      ; string size
    mov eax, 1
    syscall

    ; exit syscall
    ; syscall number -> rax -> 60
    ; arg0           -> rdi -> error code

    ; set error code to 0 
    ; more efficient than mov edi, 0 as it can be encoded in less bytes
    xor edi, edi
    mov eax, 60
    syscall

section .data
    hello: db 'Hello World!\n'
```
### Libc
```asm
; Libc Hello World Linux
global _start

; declare external functions with extern
extern puts
extern exit
_start:
    ; use System V x86_64 calling conventions 
    ; arg0 -> rdi

    ; call puts with hello world string
    lea rdi, [hello]
    call puts

    ; exit with 0 error code
    xor edi, edi
    call exit

section .data
    hello: db "Hello World!" ; use null terminated strings
```
## Hello World MacOs
```asm
; Syscall numbers are not stable on MacOs
; It seems all MacOs programs must be linked with libSystem
; MacOs symbols are prefixed with an underscore
; Relative addressing must be used for macho64
; MacOs uses the System V abi

global _main
extern _puts

_main:
    ; MacOs requires 16 byte stack alignment for function calls
    ; Since _main is called by the dynamic loader
    ; The return address will get pushed on to the stack messing up the alignment
    ; I didn't have a problem using puts with no alignment
    ; However printf segfaults if this alignment is not met
    sub rsp, 8

    lea rdi, [rel hello]
    call _puts
    add rsp, 8

    ; exit 0
    ; return value of function goes in rax
    xor eax, eax
    ret 

section .data 
    hello: db "Hello, World!" ; Double quoted strings are null terminated
```




