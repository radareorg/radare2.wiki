The disassembly output shown by the `pd` command can be configured using the 'e' command. You can get a list of them by typing `e asm.`. One of those keys is 'asm.profile' which will modify other keys depending on its value.
```
[0x00000000]> e asm.
asm.os = darwin
asm.bytes = true
asm.cmtflgrefs = true
asm.cmtright = false
asm.comments = true
asm.decode = false
asm.dwarf = false
asm.esil = false
asm.filter = true
asm.flags = true
asm.lbytes = true
asm.lines = true
asm.linescall = false
asm.linesout = false
asm.linesright = false
asm.linesstyle = false
asm.lineswide = false
asm.middle = false
asm.offset = true
asm.pseudo = false
asm.size = false
asm.stackptr = false
asm.tabs = 0
asm.trace = false
asm.ucase = false
asm.varsub = true
asm.arch = x86
asm.parser = x86.pseudo
asm.segoff = false
asm.cpu = x86
asm.profile = default
asm.xrefs = true
asm.functions = true
asm.syntax = intel
asm.nbytes = 6
asm.bits = 64
asm.lineswidth = 7
```


This is the rules it follow, if you think that we can remove a profile, or we need to add another one or modify something please say it.

```
e asm.profile=gas
```

```
default:
        asm.bytes=true
        asm.lines=true
        asm.linesout=false
        asm.lineswide=false
        asm.offset=true
        asm.comments=true
        asm.trace=false
        anal.split=true
        asm.flags=true
        asm.size=false
        asm.xrefs=true
        asm.functions=true
        scr.color=true
compact: simple
        asm.lines=true
        asm.comments=false
        scr.color=false
gas: default
        asm.lines=false
        asm.comments=false
        asm.trace=false
        asm.bytes=false
        asm.stackptr=false
        asm.offset=false
        asm.flags=true
        scr.color=false
smart: default
        asm.trace=false
        asm.bytes=false
        asm.stackptr=false
graph: default
        asm.bytes=false
        asm.trace=false
        scr.color=false
        asm.lines=false
        asm.stackptr=false
        asm.offset=$graph.offset
debug: default
        asm.trace=true
full: default
        asm.bytes=true
        asm.lines=true
        asm.linesout=true
        asm.lineswide=true
        asm.size=true
simple: default
        asm.bytes=false
        asm.lines=false
        asm.comments=true
        anal.split=false
        asm.flags=false
        asm.xrefs=false
        asm.stackptr=false
```

You can obtain help on the different options by typing : `  e?? asm `

```
              asm.os: Select operating system (kernel) (linux, darwin, w32,..)
           asm.bytes: Display the bytes of each instruction
      asm.cmtflgrefs: Show comment flags associated to branch referece
        asm.cmtright: Show comments at right of disassembly if they fit in screen
        asm.comments: Show comments in disassembly view
          asm.decode: Use code analysis as a disassembler
           asm.dwarf: Show dwarf comment at disassembly
            asm.esil: Show ESIL instead of mnemonic
          asm.filter: Replace numbers in disassembly using flags containing a dot in the name in disassembly
           asm.flags: Show flags
          asm.lbytes: Align disasm bytes to left
           asm.lines: If enabled show ascii-art lines at disassembly
       asm.linescall: Enable call lines
        asm.linesout: If enabled show out of block lines
      asm.linesright: If enabled show lines before opcode instead of offset
      asm.linesstyle: If enabled iterate the jump list backwards
       asm.lineswide: If enabled put an space between lines
          asm.middle: Allow disassembling jumps in the middle of an instruction
          asm.offset: Show offsets at disassembly
          asm.pseudo: Enable pseudo syntax
            asm.size: Show size of opcodes in disassembly (pd)
        asm.stackptr: Show stack pointer at disassembly
            asm.tabs: Use tabs in disassembly
           asm.trace: Show execution traces for each opcode
           asm.ucase: Use uppercase syntax at disassembly
          asm.varsub: Substitute variables in disassembly
            asm.arch: Set the arch to be usedd by asm
          asm.parser: Set the asm parser to use
          asm.segoff: Show segmented address in prompt (x86-16)
             asm.cpu: Set the kind of asm.arch cpu
         asm.profile: configure disassembler (default, simple, gas, smart, debug, full)
           asm.xrefs: Show xrefs in disassembly
       asm.functions: Show functions in disassembly
           scr.color: Enable/Disable colors
          asm.syntax: Select assembly syntax
          asm.nbytes: Number of bytes for each opcode at disassembly
            asm.bits: Word size in bits at assembler
      asm.lineswidth: Number of columns for program flow arrows

```