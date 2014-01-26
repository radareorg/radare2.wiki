The disassembly output shown by the 'pd' command can be configured using the 'e' command. You can get a list of them by typing `e asm.`. One of those keys is 'asm.profile' which will modify other keys depending on its value.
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
compact:
        asm_profile (cfg, "simple")
        asm.lines=true
        asm.comments=false
        scr.color=false
gas:
        asm_profile (cfg, "default")
        asm.lines=false
        asm.comments=false
        asm.trace=false
        asm.bytes=false
        asm.stackptr=false
        asm.offset=false
        asm.flags=true
        scr.color=false
smart:
        asm_profile (cfg, "default")
        asm.trace=false
        asm.bytes=false
        asm.stackptr=false
graph:
        asm_profile (cfg, "default")
        asm.bytes=false
        asm.trace=false
        scr.color=false
        asm.lines=false
        asm.stackptr=false
        asm.offset=$graph.offset
debug:
        asm_profile (cfg, "default")
        asm.trace=true
full:
        asm_profile (cfg, "default")
        asm.bytes=true
        asm.lines=true
        asm.linesout=true
        asm.lineswide=true
        asm.size=true
simple:
        asm_profile (cfg, "default")
        asm.bytes=false
        asm.lines=false
        asm.comments=true
        anal.split=false
        asm.flags=false
        asm.xrefs=false
        asm.stackptr=false
```