**Welcome to the radare2 wiki!**

## Fixing Bugs 
* CherryPick https://github.com/radare/radare2/wiki/Cherrypick
* [Coverity Access](https://github.com/radare/radare2-regressions/wiki/Coverity-Testing) ask pancake or xvilka for access, if you're going to fix bugs
* Running [the testsuite] (https://github.com/radare/radare2-regressions) under the valgrind: 
```
export VALGRIND='valgrind --leak-check=full --show-reachable=yes --track-origins=yes
--leak-resolution=high --trace-children=yes' make
```
