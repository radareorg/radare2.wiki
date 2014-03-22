ESIL stands for 'Evaluable Strings Intermedate Language'. It aims to describe a human readable representation for every opcode. Those representations can be evaluated in order to emulate code. The parser for those expressions should be implemented in an API to make it possible to extract information by analyzing the expressions easily.

Instead of most of the modern IL/IRs ESIL is not registry-machine, it is symbolic language, with infinite
set of variables (no bitness, or something), and no restrictions to their namings.

Instructions that modify the 'pc' register are branches, so, they didnt include an pc+=oplen statement, this makes the expression shorter, and allows the higher layer using them to implement delayed branching or analyze the control flow of the program.

#### Use ESIL
```
[0x00000000]> e asm.esil = true
```

Syntax
======
An opcode is translated into a comma separated list of ESIL expressions.
```
xor eax, eax    ->    eax=0,zf=1
```
Memory access is defined by brackets.
```
mov eax, [0x80480]   ->   eax=[0x80480]
```
Default size is the destination of the operation. In this case 32bits, aka 4 bytes.
```
movb $0, 0x80480     ->   1[0x80480]=0
```
Conditionals are expressed with the '?' char at the begining of the expression. this checks if the rest of the expression is 0 or not and skips the next expression if doesn't matches.
```
cmp eax, 123  ->   zf=eax?123
jz eax        ->   ?zf,pc=eax
```
So.. if you want to run more than one expression under a conditional, you'll have to write it 
```
?zf,[esp]=pc,?zf,pc=eax,?zf,esp-=4
```
Compacted expressions like `eax+=33` should be supported at some point, but can cause problems when doing quick analysis on the string.
```
eax+=33     -> eax = eax + 33
eax++       -> eax = eax + 1
```

The whitespace, newlines and other chars are ignored in esil, so the first thing to do is:
```
esil = r_str_replace (esil, " ", "", R_TRUE);
```
Syscalls are specially handled by '$' at the beginning of the expression. After that char you have an optional numeric value that specifies the number of syscall. The emulator must handle those expressions and 'simulate' the syscalls. (r_esil_syscall)

Quick analysis
==============
Here's a list of some quick checks to retrieve information from an esil string. Relevant information will be probably found in the first expression of the list.
```
indexOf('[')       ->    have memory references
indexOf("pc=")     ->    modifies program counter (branch, jump, call)
indexOf("sp=")     ->    modifies the stack (what if we found sp+= or sp-=?)
indexOf("=")       ->    retrieve src and dst
indexOf(":")       ->    unknown esil, raw opcode ahead
indexOf("$")       ->    syscall
indexOf("?")       ->    conditional
indexOf("(")       ->    is a loop (rep?)
equalsTo("")       ->    empty string, means: nop (wrong, if we append pc+=x)
```

Variables
=========
1. No predefined bitness (should be easy to extend them to 128,256 and 512bits, e.g. for MMX,SSE,AVX,Neon)
2. Infinite number (for SSA-form compatibility)
3. Register names have no specific syntax. They are just strings
4. Numbers can be specified in any base supported by RNum (dec, hex, oct, binary ...)
5. Each ESIL backend should have an associated RReg profile to describe the esil register specs

Bitarrays
=========
What to do with them? What about bit arithmetics if use variables instead of registers?

Arithmetics
===========
1. ADD ("+")
2. MUL ("*")
3. NEG ("-")
4. DIV ("/")
5. MOD ("%")


Bit arithmetics
===============
1. AND  "&"
2. OR   "|"
3. XOR  "^"
4. SHL  "<<"
5. SHR  ">>"
6. ROL  "<<<"
7. ROR  ">>>"
8. NEG  "!"

Floating point
==============

Other
=====
1. ASSIGN "="

API
===
```
r_anal_esil -> r_esil ?
r_anal_esil_cache -> (uses io.cache for memory writes/reads, and a copy of rreg), restores when disabled.
void r_anal_esil_emulate(RAnal *anal, const char *expr);
class RAnal.ESIL {
  public get_expression();
}
class RAnal.ESIL.Expression {
  public Expression(string str);
  public void emulate(RAnal);
  public bool is_jump();
  public bool is_conditional();
  public int type;
  public uint64 get_destination(); // evaluates one instruction using cache() and the returns the value of 'pc'
}
// TODO : how to retrieve src and destination operands
// TODO : using non-tree representation of expression is enought? (no parenthesis in expressions)
```
TOTHINK
=======
How to implement nops (empty string?)

How to implement REPs? we can use the '(' as a sign of loop. to repeat the block until ')'
```
edi=4,(edi=0,eax+=[10+edi],edi--,)
```
Parenthesis should be used to nest expressions? do we dont need such abstraction?

Introspection
=============
To ease esil parsing we should have a way to express introspection expressions to extract the data we want. For example. We want to get the target address of a jmp.

```
>  ao~esil,opcode
opcode: jmp 0x10000465a
esil: rip=0x10000465a
```
We need a way to retrieve the numeric value of 'rip'. This is a very simple example, but there will be more complex, like conditional ones and we need expressions to get:

- opcode type
- destination of jump
- condition depends on
- all regs modified (write)
- all regs accessed (read)

Comments
========
```
10:57 < eddyb> zf=eax?123 doesn't seem right, at least for your definition of ?
10:57 < eddyb> zf = eax == 123 for me
10:57 < eddyb> (but I don't use lowercase because readability and avoiding conflicts)
11:00 < eddyb> pancake: syscalls are a bad idea
11:02 < eddyb> and by that, I mean push EIP+2; EIP = Interrupt(N);
11:06 < eddyb> pancake: what are you talking about (negative shift)? x << n | x >> (bitsof(x) - n + 1) or something like that
13:11 < BatchDrake> Not with all of them, actually.
13:11 < BatchDrake> For instance, it would be great to group instructions for conditional expressions.
13:11 < BatchDrake> Instead of ?!zf,dothis,?!zf,dothat,?!zf,dothose
13:12 < BatchDrake> grouping everything with ?!zf,{dothis,dothat,dothose}
13:13 < BatchDrake> And well, we should define whether comparison operators work with signed or unsigned arithmetics.
13:14 < BatchDrake> Ah, and I miss a parity operator.
13:14 < BatchDrake> (or a direct bit-access syntax, without doing shifts and maskings)
13:15 < BatchDrake> PF has a humongous expressions when using only the operations we have now.
13:15 < BatchDrake> *expression
```
We need to find a shorter way to describe conditionals and flag access. maybe we can add support for macros inside the esil language, or just add new operators to simplify all the bit trickery.

About signs, we can use asm.js syntax: uint=eax|0,int=eax