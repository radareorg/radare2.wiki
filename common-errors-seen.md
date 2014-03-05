common memory errors seen with r2 can happen on the heap (free,malloc) or stack, some simple examples and error mess from glibc:


### double free

```
#include <stdio.h>
int main() {
char *foo = malloc(10);
free (foo);
free (foo);
return(0);
}
```

```
*** Error in `./a.out': double free or corruption (fasttop): 0x0000000001239010 ***
```


### pointer + n

```
#include <stdio.h>
int main() {
char *foo = malloc(10);
foo = (foo + 2);
free (foo);
return(0);
}
```

```
*** Error in `./a.out': free(): invalid pointer: 0x00000000022bb012 ***
```

### invalid next size

XXX

```
*** glibc detected *** free(): invalid next size (normal): 0x0a03c978 ***
```


### use after free

XXX


### fmt

```
r2 -c '%d%d%d%d%d%d%d%d%d%d%d%d%d%d%d%d%d%%d%d%d%d%d%d%d%d%d%d%d%d%d%d%d%d%d%%d' -d /bin/ls
```

```
*** Error in `r2': malloc(): memory corruption: 0x00000000010e3140 ***
```

### strcpy overflow

```
#include <stdio.h>
int main() {
char *foo = malloc(10);
strcpy(foo,111111111111);
return(0);
}
```

```
(gdb) bt
#0  0x00007f2d1b52f886 in __strcpy_ssse3 () from /usr/lib/libc.so.6
#1  0x00000000004005c8 in main () at n.c:5
```