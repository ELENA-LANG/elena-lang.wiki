In this tutorial we will learn how to program in ELENA. Let's start!

## Hello World -- Your First Program

We will create our first console application and learn how to print to the program console.

Let's start ELENA IDE (elide.exe in BIN sub folder)

To create our first program select: _File - New - Project_. In the open dialog we have to select: 
_Project type_ – __console__; _Namespace_ – __example1__; _Target file name_ – __example1__ and press OK.

Next let’s create a source file: _File – New – Source File_

Before continue we have to save it: _File – Save All_ (IDE will ask if the new module should be included into the project – press Yes). 

We're halfway there.

Now type the following:

    // A Hello World! program in ELENA.
    public program =
    [
        system'console writeLine("Hello World").
    ].

That's it. Now we can run it: _Debug – Run_. 

The output will be:

    Hello World

Let's review our program:

### Comments

The first line is a comment. The characters __//__ convert the rest of the line to a comment. 

_Note: ELENA uses C-style comments as well: /\*My comment block\*/_

### Program entry point

To define our program entry point we have to create a _code block_ with a public name __program__ in the root namespace.

_Note: square brackets define the code block (a closure without input parameters)_

The program symbol will be executed on start up. 

_Note: Any exception raised in it will be caught automatically_

### Sending a message

Everything in ELENA is an object. To interact with it we have to send _a message_. 
The simplest (_weak_, i.e. without an explicit signature) message consists of _an action_ and _a parameter list_.

The statement should be terminated by _a dot_.

In our example _the action_ is __writeLine__ and _the parameter list_ consists of __a single literal constant__. 
The message target is __system'console__ symbol (implementing input / output operations with a program console).

### Namespace

Any ELENA program or library consists of modules ( files with .NL extension ) containing classes and symbols. Every member of the module is referred by its fully qualified name which consists of namespace and a proper name separated by an apostrophe. The namespace itself may contain sub elements separated by apostrophes.

__system'console__ refers to the symbol __console__ declared in __system__ module

_Note: All source files (files with .L extension) located in the same folder are compiled into the corresponding module. A project file ( a file with .PRJ extension ) defines the root namespace and the output type (stand-alone executable, VM executable or a library). The project may produce several modules if it contains the files located in sub folders (the new module namespace consists of the root one and the folder relative path is split by apostrophes)._

### Literal constant

A literal string consists of zero or more characters enclosed in double quotes. 

_Note: ELENA supports both UTF8 and UTF16 literal constants_
