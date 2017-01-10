## Description

ELENA is a general-purpose, object-oriented, polymorphic language with late binding.
It features message dispatching / manipulation, dynamic object mutation, a script
engine / interpreter and group object / mix-in support.

Any program or library consists of modules containing classes and symbols.

The main way to interact with objects in ELENA is sending a message. The message name is structured
and consists of a verb, a signature and a parameter counter. The verb defines a message action,
for example read or write some data. There are only limited set of possible verbs. The signature is
user defined and describes the message parameters. If the signature is not provided the message
is considered to be generic and can be qualified (by dispatching).

If the object wants to handle the message it has to contain the method with the same name.
If no method mapping was found the flow is considered to be broken and the control goes to
the next alternative flow (exception handler) or the program is stopped. It is possible to declare
generic handler which will be called for all incoming messages.

To learn how to program with ELENA [visit the language tutorial](https://github.com/ELENA-LANG/elena-lang/wiki/Programming-with-ELENA)

See full description [here](https://github.com/ELENA-LANG/elena-lang/wiki/ELENA-Programming-Language)

The project includes ELENA documentation, standard library source code, 
samples, command-line compiler, IDE.

## OS requirements
Currently Win32-x86 (Windows 7/8/10) / Linux-I386 (alpha) platforms are supported.

## Features
- Pure polymorphic object oriented language
- Dynamic "class mutation"
- Message dispatching
- ELENA Virtual machine
- Command line 32-bit compiler
- GUI IDE & Debugger
- Unicode support (utf-8)
- Complete source code
- Number of samples
- Getting started tutorial
- Simple Assembler compiler
- Script Engine / Interpreter
- ELENA Virtual Machine Terminal
