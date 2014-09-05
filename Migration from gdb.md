To move to https://github.com/radare/radare2/wiki/Migration-from-ida

## How to display frame state (i f) ? ##

## How to step until condition is true ? ##

## How to disasemble a function (disas function) ? ##

## How to display function addr + N ? ##

`afi $$` - display function information of current offset (`$$`)



## Equivalent of "set-follow-fork-mode" gdb command
This can be done using 2 commands:

1. `dcf` - until a fork happen
2. then use `dp` to select what process you want to debug. 

## How to script radare2 ?

`r2 -i <scriptfile> ...` - run a script after loading the file

`[0x80480423]> . scriptfile` - interpret this file

`[0x80480423]> #!python` - enter python repl  (see `#!` to list all available RLang plugins)