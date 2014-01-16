do a 'make tests/git pull' to get the updates. select your
test to expand or write a new one.

writing tests for the radare test suite can be diveded in 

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