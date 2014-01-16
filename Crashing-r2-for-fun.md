### example of simple fuzz attempt


without reading any code in teh old days one could crash r2 
by simply using it. Then the famous payload of -1 met his
atoi() friends. Later Shell execution was applied. (see pn`~`)

however, here is a very simple fuzz attempt for r2 cmds:


```
$ cat lulzfuzz 
for z in  a b c d e f g h i j k l m n o p q r s t u v w x y z
 do
   for y in  a b c d e f g h i j k l m n o p q r s t u v w x y z
    do
      for x in a b c d e f g h i j k l m n o p q r s t u v w x y z
        do
         perl -e 'print "'$x$y$z' ", "\x80"x42,"\n"' | \
         r2 -qn -
  done
 done
done
```

in g we already get  ```*** Error in `r2': double free or corruption (fasttop): 0x000000000177ca90 ***```
which has been fixed minutes before with commit f8824722b246947bce37ef33ce35b0f4ffcfeb4b
"Fix double free". Damn! :)

Also, https://github.com/radare/radare2/issues/536 has been found by extending with y and z.

you could add something like 

```
valgrind --log-file=/tmp/val${x}${y}${z}.txt
``` 

run over night, then ls -l core* and less `find . -size +1000c` Use your imagination for other payloads and read the corresponding source.

valgrind output from the fuzzer with esf $payload:
```
==3253== Memcheck, a memory error detector
==3253== Copyright (C) 2002-2013, and GNU GPL'd, by Julian Seward et al.
==3253== Using Valgrind-3.9.0 and LibVEX; rerun with -h for copyright info
==3253== Command: r2 -qn -
==3253== Parent PID: 27705
==3253== 
==3253== Jump to the invalid address stated on the next line
==3253==    at 0x5B6: ???
==3253==    by 0xF00000000: ???
==3253==    by 0x4003701: dl_main (in /usr/lib/ld-2.18.so)
==3253==    by 0x4015154: _dl_sysdep_start (in /usr/lib/ld-2.18.so)
==3253==    by 0x4004AD5: _dl_start (in /usr/lib/ld-2.18.so)
==3253==    by 0x4001267: ??? (in /usr/lib/ld-2.18.so)
==3253==    by 0x2: ???
==3253==    by 0xFFF000D56: ???
==3253==    by 0xFFF000D59: ???
==3253==    by 0xFFF000D5D: ???
==3253==  Address 0x5b6 is not stack'd, malloc'd or (recently) free'd
==3253== 
==3253== 
==3253== Process terminating with default action of signal 11 (SIGSEGV)
==3253==  Bad permissions for mapped region at address 0x5B6
==3253==    at 0x5B6: ???
==3253==    by 0xF00000000: ???
==3253==    by 0x4003701: dl_main (in /usr/lib/ld-2.18.so)
==3253==    by 0x4015154: _dl_sysdep_start (in /usr/lib/ld-2.18.so)
==3253==    by 0x4004AD5: _dl_start (in /usr/lib/ld-2.18.so)
==3253==    by 0x4001267: ??? (in /usr/lib/ld-2.18.so)
==3253==    by 0x2: ???
==3253==    by 0xFFF000D56: ???
==3253==    by 0xFFF000D59: ???
==3253==    by 0xFFF000D5D: ???
==3253== 
==3253== HEAP SUMMARY:
==3253==     in use at exit: 0 bytes in 0 blocks
==3253==   total heap usage: 0 allocs, 0 frees, 0 bytes allocated
==3253== 
==3253== All heap blocks were freed -- no leaks are possible
==3253== 
==3253== For counts of detected and suppressed errors, rerun with: -v
==3253== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 2 from 2)

```
