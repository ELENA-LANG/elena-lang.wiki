In this tutorial we will see how the object interactions can be implemented. The main way to interact with objects in ELENA is message sending. The language supports general and strongly typed methods with several parameters. It is possible to declare multi and variadic methods.

Let's start with a simple example:

    import extensions.
    
    class MyClass
    {
        foo : param
        [
            console printLine("calling foo(",param,")").
        ]
    }
    
    program =
    [
        MyClass new; foo("Hello").
    ].

The output will be:

    calling foo(Hello)

In this code we declare a class - __MyClass__ with a single method - __foo__. The foo method is a general (i.e. having a signature without explicit types) and has a single parameter - __param__. 

In the main program we create a class instance (by sending a message __new__ to the class _MyClass_) 
and call a method _(When several messages are send in a row they should be separated by a semicolon)_.

General methods may have several parameters or none:

    import extensions.
    
    class MyClass
    {
        foo
        [
            console printLine("calling foo()").
        ]

        foo : param1 : param2
        [
            console printLine("calling foo(",param1,",",param2,")").
        ]
    }
    
    program =
    [
        MyClass new; foo; foo("Hello","World").
    ].

_When a message contains no parameters brackets has to be omitted_

The output will be:

    calling foo()
    calling foo(Hello,World)
                   
It is possible to declare multi-parameter general methods a la Smalltalk as well:

    import extensions.
   
    class MyClass
    {
        foo:param1 bar:param2
        [
            console printLine("calling foo(",param1,") bar(",param2,")").
        ]
    }
    
    program =
    [
        MyClass new; foo:"Hello" bar:"World".
    ].

And the result is:

    calling foo(Hello) bar(World)

In this case our actual method name is __foo:bar__.

If our method should return a value we may use a special operator(similar to Smalltalk): __^__ operator is used to 
terminate execution of the method and returns the following expression result to the calling method or symbol.

    import extensions.
    
    class MyClass
    {
        foo : param
        [
            console printLine("calling foo(",param,")").
        ]
            
        sum : n : m
        [
            console printLine("calling sum(",n,",",m,")").
        
            ^ n + m.
        ]
    }
    
    program =
    [
        var o := MyClass new.
        o foo(o sum(1,2)).
    ].

The output is:

    calling sum(1,2)
    calling foo(3)

ELENA methods always return something, so if the returning operator is skipped the compiler add the code which returns
an instance of called object. E.g.:

        foo : param
        [
            console printLine("calling foo(",param,")").

            ^ $self // auto-compiled
        ]

where built-in variable $self refers to the instance of the method class.

If our method contains only returning operator, we may simplify the code using __=__ operator:

    class MyClass
    {
        // <...>

        sum : n : m
            = n + m.
    }


The general methods accept any parameter. In case we do need to specify the parameter type, the strong typed methods
can be used:

    import extensions.
    
    class MyClass
    {
        foo(LiteralValue s)
        [
            console printLine("calling foo(literal:",s,")").
        ]
    }
    
    program =
    [
        MyClass new; foo("Hello").
    ].

The output:

    calling foo(literal:Hello).

__LiteralValue__ is a class implementing UTF8 encoded literal string. Instead of the class name we may use a type alias - __literal__

       foo(literal s)
       [
          // <...>
       ]


If we will attempt to pass an instance of another type the exception will be raised. E.g. the code:

    // <...>
    MyClass new; foo(2).
   
will raise the following exception:

    mytest'MyClass : Method foo[1] not found
    Call stack:
    system'Exception#class.new$system'LiteralValue[1]:exceptions.l(125)
    system'MethodNotFoundException#class.new$system'Object$system'Message[2]:exceptions.l(213)
    system'#inline1BF.start[1]:win32_app.l(252)
    mytest'program.#invoke[0]:test.l(49)
    system'BaseFunction.eval[0]:control.l(172)
    system'#inline1BF.start[1]:win32_app.l(37)
    system'startUp(5)

Note that we may explicitly typecast the message parameters:

    program =
    [
        var o := MyClass new.
        o foo literal:"Hello".
        o foo literal:2.
    ].

The same method __foo__ will be called. Surprisingly the second call will work as well:

    calling foo(literal:Hello)
    calling foo(literal:2)

Why? Because in this case the compiler will attempt to resolve the parameter type in run-time by sending __literal__ message to the parameter. So our code will be actually compiled as follow:

       o foo literal:"Hello".   
       o foo literal(2 literal). 

_The first parameter will be not typecasted - the parameter is already a literal string. In the second case 
the compiler ask the parameter to return the instance of LiteralValue, the method exists and the string 
representing the numeric value will be returned_.

This an example of the implicit parameter conversion, but we may always declare the method handler for supported parameter types:

    import extensions.
    
    class MyClass
    {
        foo(literal s)
        [
            console printLine("calling foo(literal:",s,")").
        ]
        
        foo(int n)
        [
            console printLine("calling foo(int:",n,")").
        ]
    }
    
    program =
    [
        var o := MyClass new.
        o foo("Hello").
        o foo(2).
    ].

The result will be:

    calling foo(literal:Hello)
    calling foo(int:2)

Of course it is not practical to declare handlers for all possible parameter types. So instead a default handler may be declared. It should start with __multi__ prefix:

    import extensions.
    
    class MyClass
    {
        foo(literal s)
        [
            console printLine("calling foo(literal:",s,")").
        ]
        
        foo(int n)
        [
            console printLine("calling foo(int:",n,")").
        ]
        
        multi foo:o
        [
            console printLine("foo : unsupported parameter:",o).
        ]
    }
    
    program =
    [
        var o := MyClass new.
        o foo("Hello").
        o foo(2).
        o foo(3l).
    ].

The output:

    calling foo(literal:Hello)
    calling foo(int:2)
    foo : unsupported parameter:3

Using default multi-method handler is more efficient than handling an exception. For example the handler may be used to explicitly convert the parameter to the expected type:

    import extensions.
    
    class MyClass
    {
        foo(literal s)
        [
            console printLine("calling foo(literal:",s,")").
        ]
        
        foo(int n)
        [
            console printLine("calling foo(int:",n,")").
        ]
        
        multi foo:o
            <= foo(o literal).
    }
    
    program =
    [
        var o := MyClass new.
        o foo("Hello").
        o foo(2).
        o foo(3l).
    ].

The output will be:

    calling foo(literal:Hello)
    calling foo(int:2)
    calling foo(literal:3)

Note that for __multi__ method a redirect shortcut code was used:

            <= foo(o literal).

is equivalent to:

            = $self foo(o literal).

In normal case the method may return any object _(alternatively we may say that it returns an instance of the super class - system'Object)_. But is is possible to explicitly specify the type of returning value:

    import extensions.

    class MyClass
    {
        type<LiteralValue> toString
            = "instance MyClass".
            
        foo(literal s)
        [
            console printLine("calling foo(literal:",s,")").
        ]
        
        foo(int n)
        [
            console printLine("calling foo(int:",n,")").
        ]
        
        multi foo:o
            <= foo(o literal).
    }
    
    program =
    [
        var o := MyClass new.
        o foo(o toString).
        o foo("Hello").
        o foo(2).
        o foo(3l).
    ].

The output:

    calling foo(literal:instance MyClass)
    calling foo(literal:Hello)
    calling foo(int:2)
    calling foo(literal:3)

The method declaration can be simplified if the type alias is used:

        literal toString
            = "instance MyClass".

Of course the method with parameters may have type prefix as well:

        type<MyClass> foo(literal s)
        [
            console printLine("calling foo(literal:",s,")").
        ]

And finally let's see how we may declare a variadic _(i.e. method accepting any number of parameters)_ method:

    import extensions.
    
    class MyClass
    {
        foo(literal s)
        [
            console printLine("calling foo(literal:",s,")").
        ]
        
        foo(int n)
        [
            console printLine("calling foo(int:",n,")").
        ]
        
        multi foo:o
            <= foo(o literal).
            
        generic foo(object<> args)
        [
            0 till(args length) do(:i)
            [
                $self foo(args[i]).
            ]
        ]
    }
    
    program =
    [
        var o := MyClass new.
        o foo("Hello",2,3l).
    ].

The output will be:

    calling foo(literal:Hello)
    calling foo(int:2)
    calling foo(literal:3)

__object<>__ specifies the parameter accepting an array of object and the prefix __generic__ is used to create a handler which implicitly accepts any number of parameters