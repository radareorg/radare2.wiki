Rasm2 uses r_asm to assemble and disassemble files or hexpair strings.

Get help : `rasm2 -h` or `man rasm2`

### Available architectures

    rasm2 -L
    _d  16         8051        PD      8051 Intel CPU
    _d  16 32      arc         GPL3    Argonaut RISC Core
    ad  16 32 64   arm         GPL3    Acorn RISC Machine CPU
    ...
    _d  8 16       6502        LGPL3   6502/NES/C64/T-1000 CPU
    a_  16 32 64   x86.nasm    LGPL3   X86 nasm assembler
    a_  16 32 64   x86.as      LGPL3   Intel X86 GNU Assembler

### Assemble

    $ rasm2 -a x86 -b 32 'mov eax, 33'
    b821000000

    $ echo 'push eax;nop;nop' | rasm2 -f -
    5090

    $ rasm2 -a x86 -b 32 -f file.asm

### Disassemble

    $ rasm2 -a x86 -b 32 -d '90'
    nop
