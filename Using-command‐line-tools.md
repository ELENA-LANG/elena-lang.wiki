## Compiling with a command-line compiler

**elena-cli** (for 32 bit) and **elena64-cli** (for 64 bit) are ELENA compiler tools used to compile and generate an executable.

### Windows

Please type <root>\bin\elena-cli and the compiler will display the helper page:

    ELENA Command-line compiler 6.6.176 (C)2005-2025 by Aleksey Rakov, ELENA-LANG Org
    elena-cli {-key} {source-file+ | project-file}
    keys:
       -el{5 | 6}   - specifying grammar compatibility
       -f{fwd=reference}   - add a forward
       -l{profile name}    - select a profile
       -m                  - turning on address mapping output
       -o{0 | 1 | 2}       - set the optimization level
       -p                  - set the base path
       -r                  - clean the compilation output
       -s{ stackReserv:n } - set the linker option - stack reserved
       -t{ template name } - load the project template
       -v                  - turn on a verbose output mode
      - w{ 0 | 1 | 2 | 3 } - set the minimal warnings level to X = { 0 | 1 | 2 | 3 }
       -xb[-]              - turn on / off a conditional boxing
       -xe[-]              - turn on / off a compile-time expression evaluation
       -xj[-]              - turn on / off jump alignment
       -xm[-]              - turn on / off auto loading module extension list
       -xp[-]              - turn on / off generation of the parameter meta info
       -xs[-]              - turn on / off 
 
To compile the simple program, all you need is to create a source file with **l** extension:

    public program()
    {
       Console.writeLine("Hello")   
    } 

And compile it:

    elena-cli sandbox.l

The output will be:

