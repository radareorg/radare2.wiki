# Set/Unset variable

# Config file

# Variable configurator

# Eval Variable in R2 source code

## Create an Eval Variable

## Get/Set value

# ANAL

* [anal.arch: Specify the anal.arch to use](http://radare.tv/a/20)
            

           anal.cpu: Specify the anal.cpu to use
          anal.depth: Max depth at code analysis
         anal.eobjmp: jmp is end of block mode (option)
           anal.esil: Use the new ESIL code analysis
        anal.hasnext: Continue analysis after each function
        anal.nopskip: Skip nops at the begining of functions
        anal.prelude: Specify an hexpair to find preludes in code
       anal.ptrdepth: Maximum number of nested pointers to follow in analysis
          anal.split: Split functions into basic blocks in analysis.

# ASM          

            asm.arch: Set the arch to be usedd by asm
            asm.bits: Word size in bits at assembler
           asm.bytes: Display the bytes of each instruction
       asm.bytespace: Separate hex bytes with a whitespace
      asm.cmtflgrefs: Show comment flags associated to branch referece
        asm.cmtright: Show comments at right of disassembly if they fit in screen
        asm.comments: Show comments in disassembly view
             asm.cpu: Set the kind of asm.arch cpu
          asm.cycles: Show cpu-cycles taken by instruction at disassembly
          asm.decode: Use code analysis as a disassembler
        asm.demangle: Show demangled symbols in disasm
           asm.dwarf: Show dwarf comment at disassembly
            asm.esil: Show ESIL instead of mnemonic
        asm.fcnlines: Show function boundary lines
          asm.filter: Replace numbers in disassembly using flags containing a dot in the name in disassembly
           asm.flags: Show flags
    asm.flagsinbytes: Display flags inside the bytes space
       asm.functions: Show functions in disassembly
          asm.indent: Indent disassembly based on reflines depth
          asm.lbytes: Align disasm bytes to left
           asm.lines: If enabled show ascii-art lines at disassembly
       asm.linescall: Enable call lines
        asm.linesout: If enabled show out of block lines
      asm.linesright: If enabled show lines before opcode instead of offset
      asm.linesstyle: If enabled iterate the jump list backwards
       asm.lineswide: If enabled put an space between lines
      asm.lineswidth: Number of columns for program flow arrows
         asm.maxrefs: Maximum number of xrefs to be displayed as list (use columns above)
          asm.middle: Allow disassembling jumps in the middle of an instruction
          asm.nbytes: Number of bytes for each opcode at disassembly
          asm.offset: Show offsets at disassembly
              asm.os: Select operating system (kernel) (linux, darwin, w32,..)
          asm.parser: Set the asm parser to use
          asm.pseudo: Enable pseudo syntax
          asm.segoff: Show segmented address in prompt (x86-16)
            asm.size: Show size of opcodes in disassembly (pd)
        asm.stackptr: Show stack pointer at disassembly
          asm.syntax: Select assembly syntax
            asm.tabs: Use tabs in disassembly
           asm.trace: Show execution traces for each opcode
           asm.ucase: Use uppercase syntax at disassembly
          asm.varsub: Substitute variables in disassembly
           asm.xrefs: Show xrefs in disassembly

# BIN

           bin.baddr: Base address where the bin isn loaded
        bin.demangle: Import demangled symbols from RBin
           bin.dwarf: Load dwarf information on startup if available
           bin.laddr: Set base address for loading binaries ('o')
          bin.maxstr: Maximum string length for r_bin
          bin.minstr: Minimum string length for r_bin
          bin.rawstr: Load strings from raw binaries
         bin.strings: Load strings from rbin on startup

# CFG

       cfg.bigendian: Use little (false) or big (true) endiannes
         cfg.datefmt: Date format (%d:%m:%Y %H:%M:%S %z)
           cfg.debug: set/unset the debugger mode
          cfg.editor: Select default editor program
        cfg.fortunes: If enabled show tips at start
       cfg.hashlimit: If the file its bigger than hashlimit don't calculate the hash
      cfg.prefixdump: Prefix for automated dump filenames
         cfg.sandbox: Sandbox mode disables systems and open on upper directories
            cfg.user: Set current username/pid
           cfg.wseek: Seek after write

# CMD
 
             cmd.bp: Command to executed every breakpoint hit
         cmd.cprompt: Column visual prompt commands
           cmd.depth: Maximum command depth
         cmd.gprompt: Graph visual prompt commands
           cmd.graph: Command executed by 'agv' command to view graphs
             cmd.hit: Command to execute on every search hit
            cmd.open: Command executed when file its opened
          cmd.prompt: Prompt commands
          cmd.repeat: Alias newline (empty command) as '..'
           cmd.stack: Command to display the stack in visual debug mode
          cmd.visual: Replace current print mode
         cmd.vprompt: Visual prompt commands
           cmd.xterm: xterm command to spawn with V@

# DBG 

        dbg.backend: Select the debugger backend
             dbg.bep: break on entrypoint (loader, entry, constructor, main)
          dbg.bpsize: Specify size of software breakpoints
           dbg.clone: Stop execution if new thread is created
           dbg.execs: Stop execution if new thread is created
          dbg.follow: Follow program counter when pc > core->offset + dbg.follow
           dbg.forks: Stop execution if fork() is done (see dbg.threads)
         dbg.profile: Path to RRunProfile file
          dbg.status: Set cmd.prompt to '.dr*' or '.dr*;drd;sr pc;pi 1;s-'
          dbg.swstep: If enabled forces the use of software steps (code analysis+breakpoint)
         dbg.threads: Stop all threads when debugger breaks (see dbg.forks)
           dbg.trace: Trace program execution (see asm.trace)
       dbg.trace.tag: Set trace tag

# DIFF

           diff.from: Set source diffing address for px (uses cc command)
             diff.to: Set destination diffing address for px (uses cc command)
      
# DIR

     dir.magic: Path to r_magic files
         dir.plugins: Path to plugin files to be loaded at startup
        dir.projects: Default path for projects
          dir.source: Path to find source files
           dir.types: Default path to look for cparse type files

# ESIL

          esil.romem: If set to true memory cannot be writen from esil
          esil.stats: Statistics from esil emulation stored in sdb

# FILE

        file.analyze: Analyze file on load. Same as r2 -c aa ..
           file.desc: User defined file description. Used by projects
      file.loadalign: Alignment of load addresses
     file.loadmethod: What to do when load addresses overlap: fail, overwrite, or append (next available)
       file.location: Is the file 'local', 'remote', or 'memory'
            file.md5: md5 sum of current file
         file.nowarn: Suppress file loading warning messages if true
       file.openmany: How many files to open at once.
           file.path: Path of current file
        file.project: Name of current project
           file.sha1: sha1 hash of current file
           file.type: Type of current file


# FS

             fs.view: Set visibility options for filesystems

# GRAPH

          graph.font: Font to be used by the dot graphs
        graph.offset: Show offsets in graphs
           graph.web: Display graph in web browser (VV)

# HEX

            hex.cols: Configure the number of columns in hexdump
          hex.flagsz: if != 0 overrides the flag size in pxa
           hex.pairs: Show bytes paired in 'px' hexdump
          hex.stride: Define the line stride in hexdump (default is 0)

# HTTP

          http.allow: http firewall. only accept clients from the comma separated IP list
           http.bind: IP address to listen on for http connections, e.g. 0.0.0.0
        http.browser: command to open http urls
        http.dirlist: Enable directory listing
        http.maxsize: Define maximum file size to upload
           http.port: Port to listen for http connections
           http.root: HTTP root directory
        http.sandbox: Sandbox the http
        http.timeout: Disconnect clients after N seconds if no data sent
          http.upget: /up/ can be GET, not only POST
         http.upload: Dnable file POST uploads in /up/<filename>
         http.uproot: Path to store uploaded files
            http.uri: Base uri to remote host proxy host

# HUD

            hud.path: Set a custom path for the HUD file

# IO

           io.autofd: change fd when opening new file automatically
           io.buffer: Load and use buffer cache if enabled
      io.buffer.from: Lower address of buffered cache
        io.buffer.to: Higher address of buffered cache
            io.cache: Enable cache for io changes
          io.enforce: Honor IO section permissions for 1=read , 2=write, 0=none
               io.ff: Fill invalid buffers with 0xff instead of returning error
              io.raw: Enable to ignore maps/sections and use raw io
               io.va: If enabled virtual address layout can be used
          io.zeromap: Double map the last opened file to address zero

# KEY

              key.f1: Run this when F1 key is pressed in visual mode
             key.f10: Run this when F10 key is pressed in visual mode
             key.f11: Run this when F11 key is pressed in visual mode
             key.f12: Run this when F12 key is pressed in visual mode
              key.f2: Run this when F2 key is pressed in visual mode
              key.f3: Run this when F3 key is pressed in visual mode
              key.f4: Run this when F4 key is pressed in visual mode
              key.f5: Run this when F5 key is pressed in visual mode
              key.f6: Run this when F6 key is pressed in visual mode
              key.f7: Run this when F7 key is pressed in visual mode
              key.f8: Run this when F8 key is pressed in visual mode
              key.f9: Run this when F9 key is pressed in visual mode

# MAGIC

         magic.depth: Recursivity depth in magic description strings

# RAP

            rap.loop: Run rap as a forever-listening daemon

# SCR

           scr.color: Enable/Disable colors
        scr.colorops: Colorize in numbers/registers in opcodes
         scr.columns: Set the columns number
            scr.echo: Show rcons output in realtime to stderr and buffer
        scr.feedback: Set visual feedback level (1=arrow on jump, 2=every key (useful for videos))
           scr.fgets: Use fgets instead of dietline for prompt input
      scr.fileprompt: Show/hide user prompt (used by r2 -q)
     scr.fix_columns: Workaround for Prompt iOS ssh client
        scr.fix_rows: Workaround for Linux TTY
             scr.fps: Show FPS indicator in Visual
       scr.highlight: Highligh that word at RCons level
            scr.html: If enabled disassembly uses HTML syntax
     scr.interactive: Start in interractive mode
            scr.nkey: Select the seek mode in visual
            scr.null: if set shows no output (disable console)
           scr.pager: Select pager program (used if output doesn't fit on window)
       scr.pipecolor: Enable colors when using pipes if true
          scr.prompt: Show/hide user prompt (used by r2 -q)
      scr.responsive: Auto-adjust Visual depending on screen (disable asm.bytes and other)
        scr.rgbcolor: Use RGB colors (no available on windows)
            scr.rows: Set the rows number
            scr.seek: Seek to the specified address on startup
             scr.tee: Pipe console output to file if not empty
       scr.truecolor: Manage color palette (0: ansi 16, 1: 256, 2: 16M)
            scr.utf8: Show UTF-8 characters instead of ANSI
           scr.wheel: Enable the use of mouse wheel in visual mode

# SEARCH

        search.align: Only catch aligned search hits
        search.chunk: Chunk size for /+ (default size is asm.bits/8
        search.conditionalrop: Use conditional jump, calls and returns for ropsearch too
     search.contiguous: Accept contiguous/adjacent search hits
          search.count: Start index number at search hits
     search.distance: Search string distance
        search.flags: If enabled all search results are flagged, else just printed r2 commands
         search.from: Search start address
           search.in: Specify search boundaries (raw, block, file, section)
        search.kwidx: Store last search index count
       search.prefix: Prefix name in search hits label
       search.roplen: Maximum number of instructions for a ROP Gadget
         search.show: Show search results while found (disable if lot of hits)
           search.to: Search end address

# STACK

      stack.anotated: Show anotated hexdump in visual debug
         stack.bytes: Show bytes instead of values in stack
         stack.delta: Define a delta for the stack dump
          stack.size: Define size of anotated hexdump in visual debug

# ZOOM

           zoom.byte: Zoom callback to calculate each byte (See pz? for help)
           zoom.from: Zoom start address
          zoom.maxsz: Zoom max size of block
             zoom.to: Zoom end address