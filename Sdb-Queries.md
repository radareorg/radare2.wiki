List all syscalls
```
k syscall/*~^0x
```
List all comments
```
k anal/meta/*~.C.
```
Show a comment at given offset:
```
k %anal/meta/[1]meta.C.0x100005000
```