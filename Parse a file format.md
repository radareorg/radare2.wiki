### Usage of r2 -nn

You can open the binary with r2 -nn to only load bin structures (like elf/Mach-O structures and so on)

### Usage of pf [[VIDEO](https://asciinema.org/a/12053)]

    Usage: pf[.key[.field[=value]]|[ val]]|[times][ [size] format] [arg0 arg1 ...]
    Examples:
     pf 10xiz pointer length string
     pf {array_size}b @ array_base
     pf [4]w[7]i     # like pf w..i... pf.             # list all formats
     pf.obj xxdz prev next size name
     pf.obj          # run stored format
     pf.obj.name     # show string inside object
     pf.obj.size=33  # set new size
    Format chars:
     e - temporally swap endian
     f - float value (4 bytes)
     c - char (signed byte)
     b - byte (unsigned)
     B - show 10 first bytes of buffer
     X - show n hexpairs (default n=1) i - %i integer value (4 bytes)
     w - word (2 bytes unsigned short in hex)
     q - quadword (8 bytes)
     p - pointer reference (2, 4 or 8 bytes)
     d - 0x%08x hexadecimal value (4 bytes)
     D - disassemble one opcode
     o - 0x%08o octal value (4 byte)
     x - 0x%08x hexadecimal value and flag (fd @ addr)
     z - \0 terminated string
     Z - \0 terminated wide string
     s - 32bit pointer to string (4 bytes)
     S - 64bit pointer to string (8 bytes)
     * - next char is pointer (honors asm.bits)
     + - toggle show flags for each offset
     : - skip 4 bytes
     . - skip 1 byte

####pf Exemples

###### elf_header:

![Struct elf_header](http://i.imgur.com/UlZENRn.png)


1. Look at the structure defined in .h or any valuable documentation about a file format
2. Convert each component type in pf symbol equivalent, for example first is **unsigned char e_ident[16];** :    
    * **unsigned char** is the type that makes up C strings. Here we have got an array of 16 elements.
    * **e_ident** should contains the Magic number: A constant numerical or text value used to identify a file format. In elf, this magic number is a magic text ('ELF'), so we better have to display/parse it like a string (z). 

`[16]z e_ident`

To set this new type in pf just use  : `pf.elf_header [16]z e_ident`

To try that new type and parse an elf :

1. Open an elf file: `r2 /bin/ls`
2. Do not forget to set the type : `pf.elf_header [16]z e_ident`
3. Run stored format at offset 0 of the elf file : `pf.elf_header @ 0`

[[VIDEO](http://asciinema.org/a/12045)]

----

The next element is an **Elf32_Half**, in the same `.h` we can see that **Elf32_Half** is a **uint16_t** or  **unsigned short int**, this type is **w** in pf format.

If we merge both previous elements we have: **[16]zw e_ident e_type**

----

We can also use pf to write/replace content in a parsed struct.
For example we can replace the parsed magic number using `=`

    pf.elf_header.e_ident=".ELO..."


    [0x00000000]> pf.elf_header.e_ident=".ELO..."
    Warning: new string is longer than previous one 
    w ".ELO..." @ 0x00000000

r2 displays the command to type to overwrite the elf magic : `w ".ELO..." @ 0x00000000`

We can also directly prepend the pf command with `.` to write without need of copy/paste the write command.

    .pf.elf_header.e_ident=".ELO..."

[[VIDEO](http://asciinema.org/a/12137)]

## Development Related (R2 Source)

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

##### ELF File Format:

###### elf_header:

![Struct elf_header](http://i.imgur.com/UlZENRn.png)

* **Offset**: `sdb_num_set (bin->kv, "elf_header.offset", 0, 0);`
* **Format**: `	sdb_set (bin->kv, "elf_header.format", "[16]zwwxxxxxwwwwww ident type machine version entry phoff shoff flags ehsize phentsize phnum shentsize shnum shstrndx", 0);`

---------

###### elf_phdr:

![Struct elf_phdr](http://i.imgur.com/zJmmJ9Z.png)

* **Offset**: `sdb_num_set (bin->kv, "elf_phdr.offset", bin->ehdr.e_phoff, 0);`
* **Format**: `sdb_set (bin->kv, "elf_phdr.format", "wxxxwwww type offset vaddr paddr filesz memsz flags align", 0);`

---------

###### elf_strtab:

* **Offset**: `sdb_num_set (bin->kv, "elf_strtab.offset", bin->strtab_section->sh_offset, 0);`
* **Size**: `sdb_num_set (bin->kv, "elf_strtab.size", bin->strtab_section->sh_size, 0);`