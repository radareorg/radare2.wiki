Do a 'make tests/git pull' to get the updates. select your test to expand or write a new one. writing tests for the radare test suite can be diveded into functional tests and tests for bugs. One can set the following test VARIABLES:

 * NAME (recommend): radare2 command being tested (e.g. px).
 * FILE (required): File argument for radare2.
 * ARGS (optional): Additional arguments for radare2. If not present no
                    additional arguments are used.
 * CMDS (required): Commands to run, one per line. Just like in interactive
                    mode.
 * EXPECT (required): Expected output.
 * FILTER (optional): Filter program (like grep or sed) to filter radare2's
                      output before comparing it with EXPECT. Useful to fix
                      random output to generate stable tests.
 * BROKEN (optional): This tests documents a bug which is not yet fixed.
 * EXITCODE (optional): Check the exit code of radare2 matches. Can be used to
                        check handling of invalid arguments.

#### Launch regressions-tests script

    ./run_tests.sh

#### Launch regressions-tests, assembly

    ./run_tests.sh t.asm' or 'make asm'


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