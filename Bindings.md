<jvoisin> Why python bindings are such a pain to get working ?
```
<l0gic> ./configure --prefix=/usr --enable=ctypes --enable=python;
(cd ./python && make); (cd ./ctypes && make); 
(cd ./libr/lang/p && make) 

 that's how i build them and it seems to work
```
Buildorder:
```
<l0gic> clone r2, clone valabind, clone bindings, build r2, build valabuild, build bindings
<jvoisin> mh, it seems to have worked
```

make sure to install valabind from git. With packages make sure to install latest *libvala-dev

surviving errors
https://github.com/radare/radare2/wiki/Error-with-building-python-bindings-%22-NRadare%22