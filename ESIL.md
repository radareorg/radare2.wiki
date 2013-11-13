ESIL stands for 'Evaluable Strings Intermedate Language'. It aims to describe a human readable representation for every opcode. Those representations can be evaluated in order to emulate code. The parser for those expressions should be implemented in an API to make it possible to extract information by analyzing the expressions easily.

Registers
=========
1. 64bit (should be easy to extend them to 128,256 and 512bits, e.g. for MMX,SSE,AVX,Neon)
2. Infinite number (for SSA-form compatibility)
3. Naming r0, r1, r99, etc.
4. Each ESIL backend should have an associated RReg profile to describe the esil register specs

Arithmetics
===========
1. ADD ("+")
2. MUL ("*")
3. NEG ("-")

Bit arithmetics
===============
1. AND
2. OR
3. XOR
4. SHL
5. SHR
3. ROL
4. ROR

Floating point
==============

Other
=====
1. MOV ("=>")

TOTHINK!
========
Basic functions support?
e.g. 
FUNC <= (r0, r1, r2, r3) => (r4, r5, r6)