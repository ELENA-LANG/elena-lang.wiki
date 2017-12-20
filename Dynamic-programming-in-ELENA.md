ELENA is an experimental dynamic programming language. In this article I would like to show some of its dynamic features.

Let's start with a multi-methods. We may declare a several methods with the same name but with different signatures. It is
also possible to declare an explicit multi-method dispatcher.

    class MyClass
    {
        // accepts the integer
        test(IntNumber n)
        [
                console writeLine:"It is a number".
        ]
    
        // accepts the string
        test(LiteralValue n)
        [
            console writeLine:"It is a literal".
        ]
    
        // default dispatcher
        multi test:n
        [
            console writeLine:"Unsupported parameter".
        ]
    }
    
    program =
    [
        object o := MyClass new.
    
        o test(2).
        o test("s").
        o test(3l).
    ].

The output is:

    It is a number
    It is a literal
    Unsupported parameter

In some cases opposite can be done as well, we may declare generic handlers which will accept any incoming messages:

    import extensions.
     
    class Example
    {
        generic
        [
            // $subject is an built-in variable containing the incoming message name
            console printLine($subject," was invoked").
        ]
     
        generic : x
        [
            console printLine($subject,"(",x,") was invoked").
        ]
     
        generic : x : y
        [
            console printLine($subject,"(",x,",",y,") was invoked").
        ]
    }
     
    program =
    [
        var o := Example new.
     
        o foo.
        o bar(1).
        o someMethod(1,2).
    ].

Output:

    foo was invoked
    bar(1) was invoked
    someMethod(1,2) was invoked

We may declare a custom dispatcher which will redirect all unmapped incoming messages to another object effectively overriding
it (some kind of dynamic mutation / code injection).

    import extensions.
    
    class Extender
    {
        // our object to extend
        object theObject.
        
        // the injected property
        object prop foo :: theField.
        
        constructor new : anObject
        [
            theObject := anObject.
        ]
        
        // custom dispatcher
        dispatch => theObject.
    }
    
    symbol program =
    [
        var anObject := 234.
      
        // adding a field
        anObject := Extender new:anObject.
    
        // setting a field value
        anObject foo := "bar".
    
        console printLine(anObject,".foo=",anObject foo).
    ].

The output is:

    234.foo=bar

The message may be dynamically dispatched. 

    class MyClass
    {
        eval
        [
           console writeLine:"eval method"
        ]                                                    

        state0
        [
           console writeLine:"state0 method"
        ]
    }  

    symbol program =
    [
       var o := MyClass new.
  
       var subj := %state0.  // a message name constant
  
       o eval.              
  
       o~subj eval           // dynamically dispatching the message
    ].

The output is:
        
    eval method
    state0 method

Though ELENA does not support multiple inheritance, using custom dispatcher we may simulate it:

    class CameraFeature =
    {
        cameraMsg
            = "camera".
    }.
     
    class MobilePhone
    {
        mobileMsg
            = "phone".
    }
     
    class CameraPhone :: MobilePhone
    {
        dispatch => CameraFeature.
    }
     
    program =
    [
       var cp := CameraPhone new.
     
       console writeLine(cp cameraMsg).
       console writeLine(cp mobileMsg).
    ].

The output is:

    camera
    phone

Now let's create a mixin object:

    import system'dynamic.
    import extensions.
     
    class Member1
    {
        literal theField := "member1 content".
    
        field = theField.
    }
    
    class Member2
    {
        eval
        [
            console printLine(
               "printing the content of the second object:",
               self field).
        ]
    }
    
    program =
    [ 
        var g := Group::(Member1 new, Member2 new).
        g eval.
    ].
 
Output is:

    printing the content of the second object:member1 content

Using ClosureTape or Tape we may dynamically build the code:

    import extensions.
    import system'dynamic.
    import system'dynamic'expressions.
    
    program =
    [
        var t1 := system'dynamic'Class::(
                    %"printText[1]",
                    system'dynamic'Tape::( 
                        2, 
                        %"tapeOp.tape_var[]", 
                        system'console, 
                        %"writeLine[1]")).

        t1 printText("Hello!!").

        var t2 := ClosureTape new(MessageClosure new(%"writeLine[1]")).
    
        t2(console,"Hello again").
    ].
    
The output is:

    Hello!!
    Hello again

