
### Create a folder with file format name in libr/bin/format

* [libr/bin/format](https://github.com/radare/radare2/tree/master/libr/bin/format)

### Create an $formatname_specs.h

This file will defines standard file format types, structures, and macros.
See for example : 
* [elf_specs.h](https://github.com/radare/radare2/blob/master/libr/bin/format/elf/elf_specs.h) 
* [pe_specs.h](https://github.com/radare/radare2/blob/master/libr/bin/format/pe/pe_specs.h)

### Files to modify to indicate new file format

* plugins.def.cfg
* libr/include/r_bin.h
* libr/bin/p/$fileformat.mk
* libr/bin/p/Makefile
* libr/bin/Jamroot

### Some Examples

* XBE - https://github.com/radare/radare2/pull/972
* COFF - https://github.com/radare/radare2/pull/645
* TE - https://github.com/radare/radare2/pull/61
