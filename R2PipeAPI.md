The r2pipe api was initially designed for NodeJS in order to support reusing the web's r2.js API from the commandline. The r2pipe module permits interacting with r2 instances in different methods:

* spawn pipes (r2 -0)
* http queries (cloud friendly)
* tcp socket (r2 -c)

```
         pipe async http tcp rap
nodejs    x     x    x    x   -
python    x     -    -    -   x
golang    x     -    -    -   -
ruby      -     -    -    -   -
perl      -     -    -    -   -
```

Examples
========

NodeJS
------
```
var r2jsapi = "./r2.js";
var r2node = require ("./");
var file = "/bin/ls";

function doSomeStuff(r) {
        var r2 = require (r2jsapi)(r);
        r2.analOp ("entry0", function(op) {
                console.log (op.size, op.opcode, op.esil);
        });
        r2.cmd ('af @ entry0', function (o) {
                r2.cmd ("pdf @ entry0", function (o) {
                        console.log (o);
                        r.quit ()
                });
        });
}

r2node.pipe (file, doSomeStuff);
r2node.launch (file, doSomeStuff);
```

Go
--
```
import "github.com/radare/go-r2pipe"

func run(r2p *R2Pipe, cmd string) string {
        res, err := r2p.Cmd(cmd)
        if err != nil {
                panic(err)
        }
        return res
}

func main() {
    r2 := NewR2Pipe("/bin/ls")
    fmt.Println(run ("pi 10"))
    fmt.Println(run ("px 64"))
}
```