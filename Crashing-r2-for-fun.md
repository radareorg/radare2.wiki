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

```valgrind --log-file=/tmp/val${x}${y}${z}.txt``` run over night, 


then 

```
ls -l core*
less `find . -size +1000c`
```
Use your imagination for other payloads and read the corresponding source.
