## How to run the program using the debugger ##
`r2 -d /bin/ls` - start in debugger mode => [[video](http://asciinema.org/a/12022)]

## How do I attach/detach to running process ? (gdb -p) ##

`r2 -d <pid>` - attach to process

`r2 ptrace://pid` - same as above, but only for io (not debugger backend hooked)

`[0x7fff6ad90028]> o-225` - close fd=225 (listed in `o~[1]:0`)

`r2 -D gdb gdb://localhost:1234` - attach to gdbserver


## How to set args/environnement variable/load a specific libraries for the debugging session of radare

Use `rarun2` (`libpath=$PWD:/tmp/lib`, `arg2=hello`, `setenv=FOO=BAR` ...) see `rarun2 -h` / `man rarun2`

## How to script radare2 ?

`r2 -i <scriptfile> ...` - run a script after loading the file => [[video](http://asciinema.org/a/12020)]

 r2 -c $@ | awk $@       - run thru awk get asm from function => [[link](http://sprunge.us/dEOK)]

`[0x80480423]> . scriptfile` - interpret this file => [[video](http://asciinema.org/a/12017)]

`[0x80480423]> #!c` - enter C repl  (see `#!` to list all available RLang plugins)  => [[video](http://asciinema.org/a/12019)]

To get `#!python` and much more, just build [radare2-bindings](https://github.com/radare/radare2-bindings)

## How to list Source code as in gdb list ?

CL TODO, see [#1783](https://github.com/radare/radare2/issues/1783)


# shortcuts

| Command       | IDA Pro       | radare2        | r2 (visual mode) | GDB |
| ------------- | ------------- |----------------|------------------|-----|
|**Analysis** |               |                |
|Analysis of everything        |`Automatically launched when opening a binary`            |`aaa or -A (aaaa or -AA for even experimental analysis)`           | `N/A`              |N/A
|**Navigation** |               |                |
|xref to        |`x`            |`axt`           | `x`              |N/A
|xref from      |`ctrl + j`     |`axf`           | `X`              |N/A
|xref to graph  |?              |`agt [offset]`  | ?                |N/A
|xref from graph|?              |`agf [offset]`  | ?                |N/A
|list functions |`alt + 1`      |`afl;is`        | `t`              |N/A
|listing        |`alt + 2`      |`pdf`           | `p`              |N/A
|hex mode       |`alt + 3`      |`pxa`           | `P`              |N/A
|imports        |`alt + 6`      |`ii`            | `:ii`            |N/A
|exports        |`alt + 7`      |`is~FUNC`       | ?                |N/A
|follow jmp/call|`enter`        |`s offset`      |`enter` or `0`-`9`|N/A
|undo seek      |`esc`          |`s-`            | `u`              |N/A
|redo seek      |`ctrl+enter`   |`s+`            | `U`              |N/A
|show graph     |`space`        |`agv`           | `V`              |N/A
|**Edit**       |               |                |
|rename         |`n`            |`afn`| `dr`            |N/A
|graph view     |`space`        |`agv`           | `V`              |N/A
|define as data |`d`            |`Cd [size]`     | `dd`,`db`,`dw`,`dW`|N/A
|define as code |`c`            |`C- [size]`     | `d-` or `du`     |N/A
|define as undefined|`u`        |`C- [size]`     | `d-` or `du`     |N/A
|define as string|`A`           |`Cs [size]`     | `ds`             |N/A
|define as struct|`Alt+Q`       |`Cf [size]`     | `dF`             |N/A
|**Debugger**   |               |                | 
|Start Process/ Continue execution|`F9`    |`dc` | `F9`             | `r` and `c`
|Terminate Process|`Ctrl+F2`    |`dk 9`          | ?                | `kill`
|Detach         |`?`            | `o-`           | ?                | `detach`
|step into      |`F7`           |`ds`            | `s`              | `n`
|step into 4 instructions | ?   | `ds 4`         | F7               | `n 4`
|step over      |`F8`           |`dso`           | `S`              | `s`
|step until a specific address|?|`dsu <addr>`    | ?                | `s`
|Run until return|`Ctrl+F7`     |`dcr`           | ?                | `finish`
|Run until cursor|`F4`          |[#249](https://github.com/radare/radare2/issues/249)| [#249](https://github.com/radare/radare2/issues/249) | N/A
|Show Backtrace |`?`            |`dbt`           | ?                | `bt`
|display Register|On register Windows|`dr all`   | Shown in Visual mode | `info registers`
|display eax    |On register Windows |`dr?eax`   | Shown in Visual mode | `info registers eax`
|display old state of all registers |? |`dro`    | ?                | ?
|display function addr + N  |?  |`afi $$` - display function information of current offset (`$$`) | ?               | ?
|display frame state     |?     |`pxw rbp-rsp@rsp`| ?               | `i f`
|How to step until condition is true |?  |`dsi`  | ?                | ?
|Update a register value |?     |`dr rip=0x456`  | ?                | `set $rip=0x456`
|**Breakpoints**   |            |                |
|Breakpoint list |`Ctrl+Alt+B`  |`db`            | ?                | `info breakpoints`
|add breakpoint |`F2`           |`db [offset]`   |`F2`              | `break`
|**Project Related**   |        |                |
|open project |                 |`Po [file]`     |                  |
|save project | automatic       |`Ps [file]`     |                  | 
|show project informations |    |`Pi [file]`     |                  |
|**Miscellaneous**   |               |                |
|options        |option menu    |`e?`            | `e`
|search         |search menu    |`/?`            | Select the zone with the cursor `c` then `/`

## Equivalent of "set-follow-fork-mode" gdb command
This can be done using 2 commands:

1. `dcf` - until a fork happen
2. then use `dp` to select what process you want to debug. 

# Common features
- r2 accepts FLIRT signatures
- r2 can connect GDB and WinDbg
- r2 can write/patch in place
- r2 have fortunes and [s]easter eggs[/s]balls of steel.
- r2 can't analyse a core file yet -> https://github.com/radare/radare2/issues/152