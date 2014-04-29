<jvoisin> Why python bindings are such a pain to get working ?
```
<l0gic> ./configure --prefix=/usr --enable=ctypes --enable=python;
(cd ./python && make); (cd ./ctypes && make); 
(cd ./libr/lang/p && make) 
```

 that's how i build them and it seems to work

Python Bindings on Windows
==========================
`<simonzack>` Python bindings on windows can be cross-compiled using cygwin targeting python3.4. Here's how I got it to work:

change this line `LDFLAGS="${LDFLAGS} -L${HOME}/.wine/drive_c/Python27/libs -lpython27"` to this: `LDFLAGS="${LDFLAGS} -L${HOME}/.wine/drive_c/Python27/libs"` on valabind-cc. We will add `-lpython34` later.

Install python libs for linking using mingw: http://www.lfd.uci.edu/~gohlke/pythonlibs/#libpython

Edit `pyconfig.h`, move the following lines:

    #ifdef _WIN64
    #define MS_WIN64
    #endif

just above `#ifdef _MSC_VER`. This is a python bug when compiling using mingw-64 which has been there and not fixed since 09'.

`cd radare2-bindings`
`./configure --with-cc=x86_64-w64-mingw32-gcc --with-cxx=x86_64-w64-mingw32-g++ --enable=python --host=x86_64-unknown-windows --with-ostype=windows --prefix=/usr`
`make w32 LDFLAGS="-L/cygdrive/c/Python34/libs -lpython34" CFLAGS=-I/cygdrive/c/Python34/include`

`import r_asm` on python, hopefully, it works!

Python ctypes is also a fine choice, but this is a blocker: https://github.com/radare/valabind/issues/23

Buildorder
==========
<l0gic> clone r2, clone valabind, clone bindings, build r2, build valabuild, build bindings
<jvoisin> mh, it seems to have worked
```

make sure to install valabind from git.

Surviving Errors
================
https://github.com/radare/radare2/wiki/Error-with-building-python-bindings-%22-NRadare%22