If you are building python bindings and running into errors regarding like this.
```
Build r_core -lr_core -lr_config -lr_cons -lr_cmd -lr_util -lr_flags -lr_asm -lr_db -lr_debug -lr_hash -lr_bin -lr_lang -lr_io -lr_anal -lr_parse -lr_bp -lr_egg -lr_reg -lr_search -lr_syscall -lr_diff -lr_socket -lr_fs -lr_magic  
valabind-cc python r_core -NRadare --swig -x --vapidir=../vapi ../vapi/r_core -I/usr/include/libr -lr_core -lr_config -lr_cons -lr_cmd -lr_util -lr_flags -lr_asm -lr_db -lr_debug -lr_hash -lr_bin -lr_lang -lr_io -lr_anal -lr_parse -lr_bp -lr_egg -lr_reg -lr_search -lr_syscall -lr_diff -lr_socket -lr_fs -lr_magic
valabind -x -x --vapidir ../vapi -o r_core.i -m r_core ../vapi/r_core --swig -NRadare
Unknown option -NRadare
Try --help
```
This is because you probably did sudo apt-get install valabind versus building from the git repo.  First off remove the old install of valabind.

`sudo apt-get purge valabind`

Clone over the git repo from radare.

`git clone git://github.com/radare/valabind`

Change directory into the folder that was created for the cloned valabind and do the following.

`make`

If you get errors like this then you need to install another package/dependency.

/valabind/main.c:11:18: fatal error: vala.h: No such file or directory
compilation terminated.

`sudo apt-get install libvala-0.16-dev`

Then retry the make of valabind.

`make`

If no errors then.

`make install`

Change directory back to /sys and reissue command to build python bindings.

`./python.sh`

Should work and now try any of the test cases in /radare2-bindings/python.

`python test-r_bin.py`

Enjoy!