**Welcome to the radare2 wiki!**

radare2 is an opensource, crossplatform reverse engineering framework.
## TODO
* [https://pad.nopcode.org/p/r2](https://pad.nopcode.org/p/r2)

## Docker Environment
* [Dockerfile Build for Master](https://github.com/radare/radare2/wiki/Dockerfile-Build-File-for-Master)
* [Dockerfile Build for Master with Java](https://github.com/radare/radare2/wiki/Dockerfile-Build-File-for-Master-with-Java)

## Development
* [Where to Report Bugs](https://github.com/radare/radare2/issues)
* [Implementing a new architecture](https://github.com/radare/radare2/wiki/Implementing-a-new-architecture)
* [Implementing a new PSEUDO-architecture](https://github.com/radare/radare2/wiki/Implementing-a-new-pseudo-architecture)
* [Implementing a new format](https://github.com/radare/radare2/wiki/Implementing-a-new-format)
* [Cherry picking from pull requests](https://github.com/radare/radare2/wiki/CherryPick)
* [Add System Command to the built-in r2 shell](https://github.com/radare/radare2/pull/2295)

## Configuration
* [Colorschemes](https://github.com/radare/radare2/wiki/Colorschemes)

## Cheatsheet
* [https://github.com/pwntester/cheatsheets/blob/master/radare2.md](https://github.com/pwntester/cheatsheets/blob/master/radare2.md)

## Bindings
* [R2Pipe API Status](wiki/R2PipeAPI)
* [Windows](wiki/R2Win)

## Documentation
* [Official website](http://www.radare.org)
* [Sdb](https://github.com/radare/sdb/wiki)
* [Comparisons](wiki/comparisons)
* [Usage Examples](wiki/Usage-Examples)
* [ESIL](wiki/ESIL)
* [Migration from ida or gdb](wiki/Migration-from-ida-or-gdb)
* [Bindings](wiki/Bindings)
* [Visual Mode](wiki/Visual-Mode)
* [Parsing a file format](https://github.com/radare/radare2/wiki/Parse-a-file-format)
* [Eval Variable](https://github.com/radare/radare2/wiki/Eval-variable)

### [[R1 Book Transcription]]

### Tools
* [Rax2](wiki/Rax2)
* [Rahash2](wiki/Rahash2)
* [Radiff2](wiki/Radiff2)
* [Rasm2](wiki/Rasm2)
* [Rafind2](wiki/Rafind2)
* [Ragg2](wiki/Ragg2)
* [Rabin2](wiki/Rabin2)
* [Rarun2](wiki/Rarun2)

## External links:
* [https://pad.nopcode.org/p/r2cs](https://pad.nopcode.org/p/r2cs)

## Scripting
(TODO)

## Fixing Bugs 
* [Coverity Access](https://github.com/radare/radare2-regressions/wiki/Coverity-Testing) ask pancake or xvilka for access, if you're going to fix bugs
* [Common Errors] (https://github.com/radare/radare2/wiki/common-errors-seen)
* Running [the testsuite] (https://github.com/radare/radare2-regressions) under the valgrind: 
```sh
export VALGRIND='valgrind --leak-check=full --show-reachable=yes --track-origins=yes --leak-resolution=high --trace-children=yes'
make
```
* Low hanging fruits - [bugs] (https://github.com/radare/radare2/labels/easy) marked as _easy_ 

## Testing

All stuff related to Tests should be addressed on the [radare2-regressions Repository](https://github.com/radare/radare2-regressions)

* [Testsuite/radare2-regressions](https://github.com/radare/radare2-regressions/wiki/Writing-tests)
* [Blackbox Testing/SimpleFuzzing](https://github.com/radare/radare2-regressions/wiki/Crashing-r2-for-fun)