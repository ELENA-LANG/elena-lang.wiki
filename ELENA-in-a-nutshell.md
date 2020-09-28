ELENA is a general-purpose language with late binding. It is multi-paradigm, combining features of functional and object-oriented programming. It supports both strong and weak types, run-time conversions, boxing and unboxing primitive types, direct usage of external libraries. Rich set of tools are provided to deal with message dispatching : multi-methods, message qualifying, generic message handlers. Multiple-inheritance can be simulated using mixins and type interfaces. Built-in script engine allows to incorporate custom defined scripts into your applications. Both stand-alone applications and Virtual machine clients are supported.

Here we will learn ELENA in details. Let's start!

## Simple program

To create a simple program in ELENA we have to create a source file (with an extension **.l**) and write the following code:

    public program()
    {
        console.writeLine("Here my first program in ELENA!")
    } 

We may compile it without creating a project file (where **elc** is a command-line compiler):

    elc program1.l

The output is:

    ELENA Command-line compiler 5.2.404 (C)2005-2020 by Alex Rakov
    
    Project : program1, Platform: STA Win32 Console
    Cleaning up...
    Compiling...
    Parsing unnamed
    Compiling unnamed
    
    Successfully compiled
    
    Linking...
    Successfully linked

It will create **program1.exe** file which we can execute:

    program1

with the following result:

    Here my first program in ELENA!


