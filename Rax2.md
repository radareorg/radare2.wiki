Rax2 allows you to convert values between positive and negative integer, float octal, binary and hexadecimal values, swap endianess.


Get help : `rax2 -h` or `man rax2`

### Some examples

    $ rax2 3+0x80
    0x83

    $ rax2 0x80+3 
    131

    $ echo 0x80+3 | rax2
    131

    $ rax2 -s 4142
    AB

    $ rax2 -S AB 
    4142
    
    $ rax2 -S < bin.foo
    ...

    $ rax2 -e 33 
    0x21000000

    $ rax2 -e 0x21000000 
    33

    $ rax2 -k 90203010
    +--[0x10302090]---+
    |Eo. .            |
    | . . . .         |
    |      o          |
    |       .         |
    |        S        |
    |                 |
    |                 |
    |                 |
    |                 |
    +-----------------+
    
### Rax2 in Radare2

You can evaluate such expressions in radare2 using the `?` command:

    [0x00000000]> ? 0x80+3
    131 0x83 0203 131.0 0000:0083 131 10000011 131.0 0.000000