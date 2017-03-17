Contents
========

+ [The simplest program](#the-simplest-program)
+ [Declaring a variable](#declaring-a-variable)
+ [Conditions](#conditions)

## The simplest program

To create a simple console program we have to declare the **program** symbol in the project root namespace:

    program =
    [
    ].

Everything in ELENA is an object. To interact with it we have to send a message. The simplest (*generic*) message consists of *an action* and a *parameter list* (separated by colons). 

The statement should be terminated by a dot (*ELENA is inspired by Smalltalk and uses its syntax notations*).

    program =
    [
        console writeLine:"Hello!".
    ].

In our example the action is **writeLine** and the parameter list consists of a single literal constant. The message target is **console** symbol (implementing input / output operations with a program console).

Several message operations can be done in a single statement:

    program =
    [
        console writeLine:"Hello!" writeLine:"How are you?".
    ].

The result will be:

     Hello!
     How are you?

## Declaring a variable

A variable can be declared in an assignment statement starting with **var** attribute:

    var myVariable := "A text".

where we declare a variable **myVariable** and initialize it with a literal constant value.

The assigning value can be an expression itself:

    program =
    [
        console writeLine:"Hello!" writeLine:"How are you?".
        var s := console readLine.
    ].

## Conditions

Conditional statement in ELENA are defined as follows:

    <Boolean expression>
       ? [ /* doSomething if TRUE*/ ]
       ! [ /*doSomehting if ELSE*/ ].

We could omit true or else part

    <Boolean expression>
       ! [ /*doSomehting if ELSE*/ ].

Usually Boolean expression is a result of a comparison operation:

    program =
    [
        console writeLine:"Hello!" writeLine:"How are you?".
        var s := console readLine.
        (s == "good")
           ? [ console writeLine:"Me too". ]
           ! [ console writeLine:"What happends?". ].
    ].   

Several conditions can be checked:

    program =
    [
        console writeLine:"Hello!" writeLine:"How are you?".
        var s := console readLine.
        (s == "good") || (s == "fine")
           ? [ console writeLine:"Me too". ]
           ! [ console writeLine:"What happends?". ].
    ].   





