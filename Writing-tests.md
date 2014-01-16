writing test for the radare test suite can be diveded in 

functional tests
tests for bugs eg.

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