# shortcuts

| Command       | IDA Pro       | radare2        | radare2 (visual mode) |
| ------------- | ------------- |----------------|-----------------------|
|xref to        |`x`            |`axt`           | ?
|xref from      |`ctrl + j`     |`axt`           | ?
|xref to graph  |?              |`agt [offset]`  | ?
|xref from graph|?              |`agf [offset]`  | ?
|list functions |`alt + 1`      |`is`            | ?
|listing        |`alt + 2`      |`pdf`           | `p`
|hex mode       |`alt + 3`      |`pxa`           | `p`
|imports        |`alt + 6`      |`ii`            | ?
|exports        |`alt + 7`      |`is~FUNC`       | ?
|follow jmp/call|`enter`        |`s offset`      |`enter` or `0`-`9`
|rename         |`n`            |`f name = offset`|?
|graph view     |`space`        |`agv`           | `V`
|define as data |`d`            |`Cd [size]`     | `Vdd`
|define as code |`c`            |`C- [size]`     | `Vd-`
|define as undefined|`u`        |`C- [size]`     | `Vd-`
|define as string|?             |`Cs [size]`     | ?
|define as struct|?             |`Cf [size]`     | ?
|add breakpoint |`F2`           |`db [offset]`   |`F2`
|options        |option menu    |`e?`            | `e`
|search         |search menu    |`/?`            | Select the zone with the cursor `c` then `/`
|continue execution|`F9`        |`dc`            | `F9`
|step in        |`F7`           |` . dcs`        | `s`
|step over      |`F8`           |`dco`           | `S`

# Common features
- r2 accepts FLIRT signatures
- r2 can connect GDB and WinDbg
- r2 can write/patch in place
- r2 have fortunes and [s]easter eggs[/s]balls of steel.
