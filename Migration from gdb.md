To move to https://github.com/radare/radare2/wiki/Migration-from-ida

## How to analyse a core file ? ##
not yet

## How to display frame state (i f) ? ##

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