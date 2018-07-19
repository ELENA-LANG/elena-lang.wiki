In this tutorial we will learn how to work with enumerable objects.

ELENA supports several different types of enumerable objects : arrays, lists, dictionaries, ranges and so on.

To be used as enumerable one, object should handle enumerator message. 

Let's consider a simple example:

    import extensions.
    
    public program =
    [
        var list := (1,2.3r,"String",3l).
        
        var it := list enumerator.
        while (it next)
        [
            console printLine(it get).
        ]
    ].

In the output every member of collection will be printed:

    1
    2.3
    String
    3

In this code we declare a static array - _list_. We send _enumerator_ message to it and assign the returned
enumerator to the variable _it_. Then we repeat the code until _next_ message returns false value. _get_ message
returns a current enumeration member.

The same pattern can be applied for any enumerable object:

    import extensions.
    import system'routines.
    
    public program =
    [
        var range := Range from:1 till:10.
        
        var it := range enumerator.
        while (it next)
        [
            console printLine(it get).
        ]
    ].

Here we generate and print a range of natural numbers from 1 till 10. The result is:

    1
    2
    3
    4
    5
    6
    7
    8
    9

Similar to C# there are a lot of extension methods which can be used for searching, counting, filtering and so on.

Let's start with a simple one - _forEach_ - executes a code for each enumeration member. The code above can be rewritten using _forEach_ extension method (declared in system'routines module) and a closure:

    import extensions.
    import system'routines.
    
    public program =
    [
       Range from:1 till:10; forEach(:item)[ console printLine(item) ].
    ].

where _(:item)[ <...> ]_ is a general closure with a single parameter.

We may further simplify our code using existing closure _extensions'routines'printingLn_

    import extensions.
    import system'routines.
    import extensions'routines.
    
    public program =
    [
        (1,2.3r,"String",3l) forEach:printingLn.
    ].

In both cases the output will be similar to our first two examples.

We may combine several extension methods in a row. For example _filterBy_ is used to filter an enumeration based on the parameter output. Only the members for which filter function returns true will be passed further. It may be used in combination with other extension methods like _forEach_.

    import extensions.
    import system'routines.
    import extensions'routines.
    import system'math.
    
    public program =
    [
        Range from:1 till:10; filterBy(:i)(i mod:2 == 0); forEach:printingLn.
    ].

_filterBy_ will return only even numbers. The output will be:

    2
    4
    6
    8

Note that _(:item)( <...> )_ is a lambda closure which is shortcut form of _(:item)[ ^<...> ]_

_summarize_ extension is used to summarize all the members of the collection:

    import extensions.
    import system'routines.
    import extensions'routines.
    import system'math.
    
    public program =
    [
        console printLine(Range from:1 till:10; filterBy(:i)(i mod:2 == 0); summarize).
    ].

The result will be a sum of first 10 even natural numbers:

    20

Using _toArray_ extension we may save our enumeration as an array:

    import extensions.
    import system'routines.
    import extensions'routines.
    import system'math.
    
    public program =
    [
        var evens := Range from:1 till:10; filterBy(:i)(i mod:2 == 0); toArray.

        console printLine("sum(",evens,")=", evens summarize).
    ].

_toArray_ will collect the enumeration member into the array. And the output is:

   sum(2,4,6,8)=20                                          

We may limit our output using _top_ extension:

    import extensions.
    import system'routines.
    import extensions'routines.
    import system'math.
    
    public program =
    [
        Range from:1 till:100; filterBy(:i)(i mod:2 == 0); top:10; forEach:printingLn.
    ].

The result will be first 10 even numbers:

    2
    4
    6
    8
    10
    12
    14
    16
    18
    20

We may combine several enumerable objects into a single collection using _zip:by_ extension:

    import extensions.
    import system'routines.
    import extensions'routines.
    
    symbol list = ("a","b","c","d").
    
    public program =
    [
        list zip:(Range from:1 to(list length)) 
            by(:ch:i)(i literal + " - " + ch literal); forEach:printingLn.
    ].
	
And the output is:

    1 - a
    2 - b
    3 - c
    4 - d

where _(:ch:i)(<...>)_ is a lambda closure with two parameters

_selectBy_ extension can be used generate a new collection based on previous one. _orderBy_ extension will sort a collection:

    import extensions.
    import system'routines.
    import extensions'routines.
    
    public program =
    [
        var list := Range from:1 to:5; selectBy(:n)(randomGenerator nextInt(100)); toArray.
        
        console printLine("sort(",list,")=",list orderBy(:p:n)(p < n)).
    ].

The result will be a randomly generated list of numbers, ordered in assenting order:

   sort(50,94,40,78,93)=40,50,78,93,94

_groupBy_ may be used to group the enumeration members into a sub collections:

    import extensions.
    import system'routines.                              
    import extensions'routines.
    
    public program =
    [
        var list := Range from:1 to:20; selectBy(:n)(randomGenerator nextInt(10)); toArray.
        
        list groupBy(:x)(x); 
        selectBy(:sub_list)(sub_list key; literal + ":" + sub_list countMembers; literal + " times");
        orderBy:ifOrdered;
        forEach:printingLn.
    ].
    
The code will count how many times a random number is encountered:

    0:2 times
    1:4 times
    2:6 times
    3:2 times
    4:2 times
    5:4 times
    6:10 times
    7:6 times
    8:2 times
    9:2 times
