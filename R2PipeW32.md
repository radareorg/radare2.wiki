How to install r2 and r2pipe for Python in Windows
==================================================

Download latest build of radare2 for Windows from:

* [http://bin.rada.re/radare2-w32-0.10.0-git.zip](http://bin.rada.re/radare2-w32-0.10.0-git.zip)

Setup the PATH environment to point to the radare2 directory or open a cmd.exe in the directory that r2 was expanded. You can also get a shell in r2 by dragging any file on it.

***
Running Python scripts in radare2
---------------------------------

Download Python (2 or 3, for 32 or 64 bit, it doesn’t matters):

* https://www.python.org/downloads/

```
> !pip install r2pipe
> #!pipe python
import r2pipe
r2 = r2pipe.open()
print(r2.cmd("pd 3"))
```

You can also run this script from the shell in a .bat file:
```
> radare2.exe -qi test.py target.exe
```

It is also possible to use the r2pipe api in a external script:

```
> type test.py
import r2pipe
r2 = r2pipe.open("rax2.exe")
print(r2.cmd("pd 3"))
> python test.py
...
```

Running NodeJS scripts in radare2
---------------------------------

Download [NodeJS](https://www.nodejs.org) (>=4) (requires python2 if you plan to install syspipe because of node-gyp)

The Windows port of r2pipe.js only supports async methods at the moment.

```
> type index.js
var r2p = require('r2pipe');
r2p.open('rax2.exe', function(r2) {
  r2.cmd('pd 3', function(x) {
    console.log(x);
    r2.quit();
  });
});
```

You can also invoke nodejs scripts from command like in python:

```
> radare2 -qi test.js target.exe
```
Or directly from the r2 shell:


```
> cat test.js
require('r2pipe').lpipe(function(r2) {
  r2.cmd('pd 3', console.log(x));
});

> #!pipe node test.js
...
> . test.js  # same as above
...
```