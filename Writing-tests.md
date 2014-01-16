do a 'make tests/git pull' to get the updates. select your
test to expand or write a new one.

writing tests for the radare test suite can be diveded in 

1.functional tests
2. tests for bugs eg.

### 1. functional tests
	
```
# STI instruction
NAME="x86: [STI]"
FILE=malloc://32
CMDS='
e asm.arch=x86
e asm.bits=32
wx FB
pi 1
'
EXPECT='sti
'

run_test
```

### 2. bug test

```
NAME='yank-doublefree'
IGNORE_ERR=1
BROKEN=
FILE=-
ARGS=
CMDS='y -5
y -5
?e ok
'
EXPECT='ok
'

run_test
```