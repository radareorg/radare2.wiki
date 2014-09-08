libr/bin/format/*/*.h

https://github.com/radare/radare2/blob/a8d3136bd38f377141aba2bcc0c69306cab7c6b3/libr/bin/format/elf/elf.c#L28

https://github.com/radare/radare2/blob/a8d3136bd38f377141aba2bcc0c69306cab7c6b3/libr/bin/format/elf/elf.c#L29

https://github.com/radare/radare2/blob/a8d3136bd38f377141aba2bcc0c69306cab7c6b3/libr/bin/format/elf/elf.c#L147-L148


https://github.com/radare/radare2/blob/a8d3136bd38f377141aba2bcc0c69306cab7c6b3/libr/bin/format/elf/elf.c#L81-L82

### Set Offset

To set the offset of a Section use 

### Set Size

### Set Format

#### Converting structs to pf format


#### Examples

* ELF:

    * elf_header:


![Struct elf_header](http://i.imgur.com/UlZENRn.png)

        * **Offset**: `sdb_num_set (bin->kv, "elf_header.offset", 0, 0);`
        * **Format**: `sdb_set (bin->kv, "elf_header.format", "qqxxxx ident ident2 type machine version entry", 0);`

    * elf_phdr:

        * **Offset**: `sdb_num_set (bin->kv, "elf_phdr.offset", bin->ehdr.e_phoff, 0);`
        * **Format**: `sdb_set (bin->kv, "elf_phdr.format", "wxxxwwww type offset vaddr paddr filesz memsz flags align", 0);`

    * elf_strtab:

        * **Offset**: `sdb_num_set (bin->kv, "elf_strtab.offset", bin->strtab_section->sh_offset, 0);`
        * **Size**: `sdb_num_set (bin->kv, "elf_strtab.size", bin->strtab_section->sh_size, 0);`