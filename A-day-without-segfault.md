one for the ...

```
#include <setjmp.h>
#include <signal.h>

static jmp_buf jbuf;
static void catch_segv()
{
    longjmp(jbuf, 1);
}

int main()
{
    //int *p = NULL;
    int *p = 0;

    signal(SIGSEGV, catch_segv);
    if (setjmp(jbuf) == 0) {
        printf("%d\n", *p);
    } else {
        printf("This core dump is protected by the r2 segfault liberation army!\n");
        system("r2 -c 'q' /bin/ls 2>/dev/null");
    }
    return 0;
}
```