## The simplest program

To create a simple console program we have to declare the **program** symbol in the project root namespace:

    program =
    [
    ].

Everything in ELENA is an object. To interact with it we have to send a message. The simplest (*generic*) message consists of *an action* and a *parameter list* (separated by colons). 

The statement should be terminated by a dot (*ELENA is inspired by Smalltalk and uses its syntax notations*).

    program =
    [
        console writeLine:"Hello World!".
    ].

In our example the action is **writeLine** and the parameter list consists of a single literal constant. The message target is **console** symbol (implementing input / output operations with a program console).

The result will be:

     Hello World!



