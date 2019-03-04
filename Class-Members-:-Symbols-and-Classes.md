A typical module contains the list of class members : symbols and classes

    module_member ::=
       visibility? symbol_attributes? identifier symbol_declaration
       | visibility? class_attributes? identifier class_declaration

### Visibility

    visibility ::=
       "public"
       | "internal"

A declared symbol or class can be internal or public. The internal symbol cannot be accessed outside its module.
If the visibility attribute is skipped the member is internal.

## Symbols

Symbols are the named expression. They are used to declare constant symbols, singletons and class symbols

    symbol_declaration ::=
       visibility? prefix? scope_attribute? identifier "=" expression ";"

    visibility ::=
       "public"
       | "internal"

    prefix ::=
       "const"
       | "preloaded"

    scope_attribute ::=
       "symbol"
       | "static"

### Simple symbols

    symbol_declaration ::=
       visibility? "symbol"? identifier "=" expression ";"
