| Analysis | radare2 | IDA | Hopper
-----------|---------|-----|-------
| Call/syscall recognition     | yes | yes | yes
| Cross-references             | yes | yes | yes
| DWARF support                | yes | yes | yes
| dSym support                 | yes | yes | yes
| Graph View                   | yes | yes | yes
| ROP-gadget finder            | yes | no  | no
| Signature recognition        | yes | yes | yes
| Custom structures definition | yes | yes | no
| Type support                 |  yes| yes | yes
| [FLIRT]( https://www.hex-rays.com/products/ida/tech/flirt/in_depth.shtml ) support | yes | yes | no

| Architecture |  radare2|        IDA|    Hopper
---------------|---------|----------|---------------
|ARM           | yes     |    yes   |     yes
|CSR           | yes     |    no    |     no
|Java/[Dalvik]( https://source.android.com/devices/tech/dalvik/index.html )|   yes|    yes|    no
|[TMS320C55x+]( http://www.ti.com/lit/ug/spru393/spru393.pdf )|   yes|    no|     no
|[v850]( http://www.renesas.com/products/mpumcu/v850/index.jsp )|  yes|    yes|    no
|x86 and x64   | yes     |    yes   |     yes

| Bindings | radare2 | IDA | Hopper
-----------|---------|-----|-------
|Javascript|   yes   |     [yes]( http://www.hexblog.com/?p=101 )|    no
|Lua       |   yes   | no  |  no
|Python    |   yes   | yes |  yes
|Vala      |  yes    | no  |  no

| Debugger | radare2 | IDA | Hopper
-----------|---------|-----|-------
|Breakpoints|   yes|    yes|    yes
|Process attaching|     yes|    yes|    no
|Remote debugging|      yes|    yes|    yes
|Tracing    |       yes|    yes|    no

| Decompilation | radare2 | IDA | Hopper
----------------|---------|-----|-------
|ARM            |   no    | yes |  yes
|x64            |   no    | yes |  yes
|x86            |   no    | yes |  yes

| Patching | radare2 | IDA | Hopper
-----------|---------|-----|-------
|Patches generation|    yes|    no|     no
|Shellcode compilation| yes|    no|     no
|Writing/patching opcodes|      yes|    no|     yes

| Platforms | radare2 | IDA | Hopper
------------|---------|-----|-------
|Android|       yes|    no|     no
|BSD|   yes|    no|     no
|iPhone|        yes|    no|     no
|Linux| yes|    yes|    yes
|OSX|   yes|    yes|    yes
|Windows|       yes|    yes|    only Hopper v2

| Extensibility | radare2 | IDA | Hopper
----------------|---------|-----|-------
|Exposed IL           |    yes|    no|     no
|Open database format |  [yes]( http://github.com/radare/sdb )|    no  |    no
|Plugins support      | yes|    yes|    yes

|Prices and support | radare2 | IDA | Hopper
--------------------|---------|-----|-------
|Free (as in beer)  | yes     | between 450€ and 2700€ | between 65€ and 125€
|Free (as in freedom)|  yes   | no  | no
|Open bugtracker    | [yes]( https://github.com/radare/radare2/issues )| no | [yes]( http://www.hopperapp.com/bugtracker/ )
|Professional customers support|        no|     yes|     yes

| Project management | radare2 | IDA | Hopper
---------------------|---------|-----|-------
|Collaborative work  |   wip   | Via plugins | no
|Saving and exporting|   yes   | yes | yes

|User interface | radare2 | IDA | Hopper
----------------|---------|-----|-------
|CLI            |   yes   | yes |  no
|GUI            |   no    | yes |  yes
|Themes support |  [yes]( https://github.com/radare/radare2/wiki/Colorschemes )|    yes|    yes
|Web interface| [wip]( http://cloud.rada.re/ )|    no|     no
