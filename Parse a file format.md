
# File format Parsing => Low Level in r2 code

### Set Offset

To set the offset of a Section use : 

    sdb_num_set (bin->kv, [1], [2], 0);

* [1] : "struct_name.offset"
* [2] : offset

### Set Size

     sdb_num_set (bin->kv, [1], [2], 0);`

* [1] : "struct_name.size"
* [2] : size

### Set Format

     sdb_set (bin->kv, [1], [2], 0);

* [1] : "struct_name.format"
* [2] : "pfformat name_type1 name_type2"

#### Converting structs to pf format


#### Examples

* ELF File Format:

* elf_header:

![Struct elf_header](http://i.imgur.com/UlZENRn.png)

* **Offset**: `sdb_num_set (bin->kv, "elf_header.offset", 0, 0);`
* **Format**: `	sdb_set (bin->kv, "elf_header.format", "[16]zwwxxxxxwwwwww" ident type machine version entry phoff shoff flags ehsize phentsize phnum shentsize shnum shstrndx", 0);`

---------

* elf_phdr:

![Struct elf_phdr](http://i.imgur.com/zJmmJ9Z.png)

* **Offset**: `sdb_num_set (bin->kv, "elf_phdr.offset", bin->ehdr.e_phoff, 0);`
* **Format**: `sdb_set (bin->kv, "elf_phdr.format", "wxxxwwww type offset vaddr paddr filesz memsz flags align", 0);`

---------

* elf_strtab:

* **Offset**: `sdb_num_set (bin->kv, "elf_strtab.offset", bin->strtab_section->sh_offset, 0);`
* **Size**: `sdb_num_set (bin->kv, "elf_strtab.size", bin->strtab_section->sh_size, 0);`