## How to analyse a core file ? ##
not yet

## How to set a break point ? ##
All work with breakpoints can be done with 'db*' commands. For example you need to run 'db 0x234' to set breakpoint on 0x234 address or 'db sym.printf' to set breakpoint on printf function.

## How to display state of stack (i s) / backtrace ? ##

## How to display frame state (i f) ? ##

## display state of all register/one register (i r/i rax) ? ##
'dr all' - display state of all registers

'dro' - display old state of all registers

'dr?r10' - display value of r10 register

## How to update a register value ? ##

'dr r10=0x456' - set value of r10 register to 0x456

## How to step until condition is true ? ##

## How to disasemble a function (disas function) ? ##

## How to display function addr + N ? ##

## How do I attach/detach to running process ? (gdb -p) ##

## How to script radare2 ?


### -- windows -- ###

## How to repair a broken import address table ? ##

