Windows
=======

Installation instructions to run radare2 on Windows:

* Check if python is installed already

```
[Code]
function python_is_installed() : Boolean;
var 
  key : string;
begin
  //check registry 
   key := 'software\Python\PythonCore\3.3\InstallPath'
   Result := not RegValueExists(HKEY_LOCAL_MACHINE,Key,'');   
end;
```

* Download latest 2.x python:

[https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi](https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi)

Usage of IDP: inno-download-plugin https://code.google.com/p/inno-download-plugin/
+ chain 

```
Filename: "msiexec"; Parameters: "/i ""{app}\deploy\python-3.3.2.msi"" /qb! ALLUSER=1 ADDLOCAL=ALL"; WorkingDir: "{app}\deploy"; Flags: 32bit; Check: python_is_installed
```

* Install PIP:

[https://bootstrap.pypa.io/get-pip.py](https://bootstrap.pypa.io/get-pip.py)

Same as previous

* Download radare2

[http://radare.org/get/pkg/radare2-w32-0.9.9-git.zip](http://radare.org/get/pkg/radare2-w32-0.9.9-git.zip)

 * Uncompress and add the destination folder to the PATH environment variable.

**Already done**

* Download radare2-python

[http://lolcathost.org/b/radare2-bindings-w32-0.9.9-git.zip](http://lolcathost.org/b/radare2-bindings-w32-0.9.9-git.zip)

* Uncompress, move all the content to your python installation directory, under `Lib\site-packages`, for example:

`C:\Python27\Lib\site-packages\r2\`

* Test the installation by starting a python shell and typing: `import r2.r_core`