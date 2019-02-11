ELENA uses LL(1) grammar. It is an analytical grammar, meaning that the role of the terminal token is defined by its position in the statement. As a result the grammar lacks the keywords ( instead user-defined attributes are used ) and there are no reserved words. For example, it is possible to write the following code:

    class class;
    
    singleton Tester
    {
        do(var class class)
        {        
        }
    }
    
    public program()
    {
        var class class := new class();
            
        Tester.do(class);
    }
                                                          
where **class** is used as an attribute to declare a new class, as a identifier type and as an identifier.
