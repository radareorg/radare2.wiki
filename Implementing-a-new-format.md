### Create a folder with file format name in libr/bin/format

* [libr/bin/format](https://github.com/radare/radare2/tree/master/libr/bin/format)

### Create an $formatname_specs.h (optional)

This file will defines standard file format types, structures, and macros.
See for example : 
* [elf_specs.h](https://github.com/radare/radare2/blob/master/libr/bin/format/elf/elf_specs.h) 
* [pe_specs.h](https://github.com/radare/radare2/blob/master/libr/bin/format/pe/pe_specs.h)

### Static plugins in core

* plugins.def.cfg
* libr/include/r_bin.h
* libr/bin/p/Makefile
* libr/bin/Jamroot

### Some Examples

* XBE - https://github.com/radare/radare2/pull/972
* COFF - https://github.com/radare/radare2/pull/645
* TE - https://github.com/radare/radare2/pull/61
* Zimgz - https://github.com/radare/radare2/commit/d1351cf836df3e2e63043a6dc728e880316f00eb
* OMF - https://github.com/radare/radare2/commit/44fd8b2555a0446ea759901a94c06f20566bbc40