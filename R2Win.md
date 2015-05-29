Windows
=======

Installation instructions to run radare2 on Windows:

* Download latest 2.x python:

[https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi](https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi)

* Install PIP:

[https://bootstrap.pypa.io/get-pip.py](https://bootstrap.pypa.io/get-pip.py)

* Download radare2

[http://radare.org/get/pkg/radare2-w32-0.9.9-git.zip](http://radare.org/get/pkg/radare2-w32-0.9.9-git.zip)

 * Uncompress and add the destination folder to the PATH environment variable.

* Download radare2-python

[http://radare.org/get/pkg/radare2-w32-python-0.9.9.zip](http://radare.org/get/pkg/radare2-w32-python-0.9.9.zip)

* Uncompress, move all the content to your python installation directory, under `Lib\site-packages`, for example:

`C:\Python27\Lib\site-packages\r2\`

* Rename all the `.dll` files to `.pyd` and create an empty `__init__.py` file.

* Test the installation by starting a python shell and typing: `import r2.r_core`