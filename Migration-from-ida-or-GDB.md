## How to run the program using the debugger ##
`r2 -d /bin/ls` - start in debugger mode

## How do I attach/detach to running process ? (gdb -p) ##

`r2 -d <pid>` - attach to process

`r2 ptrace://pid` - same as above, but only for io (not debugger backend hooked)

`[0x7fff6ad90028]> o-225` - close fd=225 (listed in `o~[1]:0`)

## How to script radare2 ?

`r2 -i <scriptfile> ...` - run a script after loading the file

`[0x80480423]> . scriptfile` - interpret this file

`[0x80480423]> #!python` - enter python repl  (see `#!` to list all available RLang plugins)


# shortcuts

| Command       | IDA Pro       | radare2        | r2 (visual mode) | GDB |
| ------------- | ------------- |----------------|------------------|-----|
|**Navigation** |               |                |
|xref to        |`x`            |`axt`           | `x`
|xref from      |`ctrl + j`     |`axt`           | `X`
|xref to graph  |?              |`agt [offset]`  | ?
|xref from graph|?              |`agf [offset]`  | ?
|list functions |`alt + 1`      |`afl;is`        | `t`
|listing        |`alt + 2`      |`pdf`           | `p`
|hex mode       |`alt + 3`      |`pxa`           | `P`
|imports        |`alt + 6`      |`ii`            | `:ii`
|exports        |`alt + 7`      |`is~FUNC`       | ?
|follow jmp/call|`enter`        |`s offset`      |`enter` or `0`-`9`
|undo seek      |`esc`          |`s-`            | `u`
|redo seek      |`ctrl+enter`   |`s+`            | `U`
|show graph     |`space`        |`agv`           | `V`
|**Edit**       |               |                |
|rename         |`n`            |`f name = offset`| `dr`
|graph view     |`space`        |`agv`           | `V`
|define as data |`d`            |`Cd [size]`     | `Vdd`
|define as code |`c`            |`C- [size]`     | `Vd-`
|define as undefined|`u`        |`C- [size]`     | `Vd-`
|define as string|`A`             |`Cs [size]`     | ?
|define as struct|`Alt+Q`             |`Cf [size]`     | ?
|**Debugger**   |               |                | 
|Start Process/ Continue execution|`F9`        |`dc`            | `F9` | `r` and `c`
|Terminate Process|`Ctrl+F2`        |`dk 9`            | ? | `kill`
|Detach|`?` | `o-` | `detach`
|step into        |`F7`           |`ds`        | `s` | `n`
|step into 4 instructions        |?           | `ds 4`       | F7 | `n 4`
|step over      |`F8`           |`dso`           | `S` | `s`
|step until a specific address      |?           |`dsu <addr>`           | ? | `s`
|Run until return      |`Ctrl+F7`           |`dcr`           | ?               | `finish`
|Run until cursor      |`F4`           |[#249](https://github.com/radare/radare2/issues/249)          | [#249](https://github.com/radare/radare2/issues/249)
|Show Backtrace     |`?`           |`dbt`           | ?               | `bt`
|display Register     |On register Windows          |`dr all`           | Shown in Visual mode              | `info registers`
|display eax     |On register Windows          |`dr?eax`           | Shown in Visual mode               | `info registers eax`
|display old state of all registers     |?          |`dro`           | ?               | ?
|display function addr + N     |?          |`afi $$` - display function information of current offset (`$$`)           | ?               | ?
|display frame state     |?          |`pxw rbp-rsp@rsp`           | ?               | `i f`
|How to step until condition is true     |?          |`dsi`           | ?               | ?
|Update a register value     |?          |`dr rip=0x456`           | ?               | `set $rip=0x456`
|**Breakpoints**   |               |                |
|Breakpoint list |`Ctrl+Alt+B`           |`db`   | ?               | `info breakpoints`
|add breakpoint |`F2`           |`db [offset]`   |`F2`              | `break`
|**Project Related**   |               |                |
|open project |           |`Po [file]`   |              |
|save project |           |`Ps [file]`   |              | 
|show project informations |           |`Pi [file]`   |              |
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