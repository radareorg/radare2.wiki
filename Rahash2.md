Rahash2 compute checksums of files or strings using various algorithm

Get help : `rahash2 -h` or `man rahash2`

### Some examples

#### Available algorithms

    $ rahash2 -L list all available algorithms
    md5 sha1 sha256 sha384 sha512 crc16 crc32 md4 xor xorpair parity entropy hamdist pcprint mod255 xxhash adler32

#### Calculate crc32 of given file

    $ rahash2 -qa crc32 /bin/ls
    
    6e316348
#### Calculate entropy of file every 512 bytes

    $ rahash2 -a entropy -Bb 512 /bin/ls

    0x00000000-0x00000200   1.993909:   24% [##########-----------------------------------]
    0x00000200-0x00000400   3.319752:   41% [##################---------------------------]
    0x00000400-0x00000600   0.975816:   12% [#####----------------------------------------]
    ...
    0x0000f000-0x0000f200   5.979125:   74% [#################################------------]
    0x0000f200-0x0000f400   5.714220:   71% [###############################--------------]
    0x0000f400-0x0000f600   5.687564:   71% [###############################--------------]
    ...
    0x0001aa00-0x0001ac00   1.578844:   19% [########-------------------------------------]
    0x0001ac00-0x0001ae00   1.295992:   16% [#######--------------------------------------]
    0x0001ae00-0x0001b000   0.000000:    0% [---------------------------------------------]


#### Show randomkey art for given string
    
    $ rahash2 -ks "hello world"

    sha256
    +--[0x00000000]---+
    |                 |
    |                 |
    |          ..     |
    |         =.o.    |
    |     ...So* +.   |
    |    ..oooB.#  .  |
    |    ...o+oB O..  |
    |    .. +o..++o . |
    |   ..++oE o*=+.  |
    +-----------------+
