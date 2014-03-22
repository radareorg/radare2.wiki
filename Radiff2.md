Radiff2 implements many binary diffing algorithms for data and code

Get help : `radiff2 -h` or `man radiff2`


###
    $ radiff2 -C /bin/true /bin/false
    
    fcn.004013e4  0x4013e4 | UNMATCH  (0.117117) | 0x4013e8  fcn.004013e8
    fcn.00401439  0x401439 |   MATCH  (1.000000) | 0x401449  fcn.00401449
    fcn.00401479  0x401479 | UNMATCH  (0.020408) | 0x401489  fcn.00401489
    ...
    sym.imp.__freading  0x401250 |   MATCH  (1.000000) | 0x401250  sym.imp.__freading
    fcn.00401256  0x401256 |   MATCH  (1.000000) | 0x401256  fcn.00401256
    sym.imp.realloc  0x401260 |   MATCH  (1.000000) | 0x401260  sym.imp.realloc
    ...
    sym.imp.fseeko  0x4012c0 |   MATCH  (1.000000) | 0x4012c0  sym.imp.fseeko
    fcn.004012c6  0x4012c6 |   MATCH  (1.000000) | 0x4012c6  fcn.004012c6
    fcn.00403e35  0x403e35 |     NEW  (0.240000)

###

    $ radiff2 −pd /bin/true /bin/false
    
    0x00000000 7f454c4602010100000000000000000002003e0001000000e413400000000000..
    0x000011d3 4f20006819000000e950feffffff25024f2000681a000000e940feffffff25fa..
    ...
    