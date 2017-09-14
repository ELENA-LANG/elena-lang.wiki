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
    program =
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


