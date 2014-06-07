## How to analyse a core file ? ##
not yet

## How to run the program using the debugger ##
`r2 -d /bin/ls` - start in debugger mode

`dc` - continue execution of all children

## How to set a break point ? ##
All work with breakpoints can be done with 'db*' commands. For example you need to run 'db 0x234' to set breakpoint on 0x234 address or 'db sym.printf' to set breakpoint on printf function.

## How to display state of stack (i s) / backtrace ? ##

`dbt` - show backtrace

## How to display frame state (i f) ? ##

## display state of all register/one register (i r/i rax) ? ##
`dr=` - display registers in columns and colorize new values

`dr all` - display state of all registers

`dro` - display old state of all registers

`dr?r10` - display value of r10 register

## How to update a register value ? ##

'dr r10=0x456' - set value of r10 register to 0x456

## How to step into and over?

`ds` - perform a step into

`ds 4` - same as `4ds`, step into 4 instructions

`dso` - step over calls

## How to step until a specific address? ##

`dsu <addr>` - step until program counter reaches <addr>

## How to step until condition is true ? ##

## How to disasemble a function (disas function) ? ##

## How to display function addr + N ? ##

`afi $$` - display function information of current offset (`$$`)

## How do I attach/detach to running process ? (gdb -p) ##

`r2 -d <pid>` - attach to process

`r2 ptrace://pid` - same as above, but only for io (not debugger backend hooked)

`[0x7fff6ad90028]> o-225` - close fd=225 (listed in `o~[1]:0`)

## Equivalent of "set-follow-fork-mode" gdb command

This can be done using 2 commands:
1. `dcf` - until a fork happen
2. then use `dp` to select what process you want to debug. 

## How to script radare2 ?

`r2 -i <scriptfile> ...` - run a script after loading the file

`[0x80480423]> . scriptfile` - interpret this file

`[0x80480423]> #!python` - enter python repl  (see `#!` to list all available RLang plugins)