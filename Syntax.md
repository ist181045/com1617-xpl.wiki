The language's syntax is summarized below. The following considerations were made: Fixed type elements are be literals, parenthesis group elements, alternative elements are separated by a vertical bar (or pipe), optional elements are wrapped by square brackets, elements that occur zero or more times are wrapped by ⟨ and ⟩. Some elements in the syntax may be elements of the language described if represented in fixed type (e.g., parenthesis).

|                  _file_ | ⟨ _declaration_ ⟩                                                                                                       |
|------------------------:|:------------------------------------------------------------------------------------------------------------------------|
|           _declaration_ | _variable_**;** \| _function_                                                                                           |
|              _variable_ | [ _qualifier_ ] _type identifier_ [ **=** _expression_ ]                                                                |
|              _function_ | [ _qualifier_ ] ( _type_ \| **procedure** ) _identifier_**(** [ _variables_ ] **)** [ **=** _literal_ ] [ _body_ ]      |
|             _variables_ | _variable_ ⟨ **,** _variable_ ⟩                                                                                         |
|                  _type_ | **integer** \| **real** \| **string** \| [ _type_ ]                                                                     |
|                  _body_ | _block_                                                                                                                 |
|                 _block_ | { ⟨ _declaration_ ⟩ ⟨ _instruction_ ⟩ }                                                                                 |
|             _statement_ | _expression_**;** \| _expression_**!** \| _expression_**!!**                                                            |
|                         | **next** \| **stop** \| **return**                                                                                      |
|                         | _conditional-statement_ \| _iteration-statement_ \| _block_                                                             |
| _conditional-statement_ | **if (** _expression_ **)** _statement_ ⟨ **elsif (** _expression_ **)** _statement_ ⟩ [ **else** _statement_ ]         |
|   _iteration-statement_ | **while (** _expression_ **)** _statement_                                                                              |
|                         | **sweep**( **+** \| **-** ) **(** _lvalue_ **:** _expression_ **:** _expression_ [**:** _expression_] **)** _statement_ |
|           _expressions_ | _expression_ ⟨ **,** _expression_ ⟩                                                                                     |


Types, identifiers, literals, and expressions definitions
---------------------------------------------------------

Some definitions have been left out of the syntax: [data types](Data-Types), *identifier* (see [identifiers](Expressions#Identifiers)), *literal* (see [literals](Lexical-Conventions#Literals)), expressions (see [expressions](Expressions)).


Left-values
-----------

*Left-values* are memory positions that can be modified (except when not allowed by certain data types). An expression's elements that can be used as *left-values* can be found and individually identified in the [expressions' semantics](Expressions).


Files
-----

The main file is the file containing the [main function](Functions#Main-function-and-program-execution).


Variable declarations
---------------------

A variable declaration always indicates a [data type](Data-Types) and an [identifier](Names-Manipulation).

Examples:

- Integer: `int i`
- Real: `real r`
- String: `string s`
- Pointer to integer: `[int] p1` (equivalent to `int *` in C)
- Pointer to real: `[real] p2` (equivalent to `double *` in C) 
- Pointer to string: `[string] p3` (equivalent to `char **` in C) 
- Pointer to pointer to int: `[[int]] p4` (equivalent to to `int **` in C)


Global symbols
--------------

By default, symbols are private within a module and can't be imported by modules.

The `public` marker allows an identifier to be declared as public, making it accessible to other modules.

The `use` marker (optional for functions) allows the declaration of entities defined in other modules. Entities can't be initialized in an imported declaration.

Examples:

- Variable declaration private to a module: `real pi = 22.0/7` /* [Proof that 22/7 exceeds π](https://en.wikipedia.org/wiki/Proof_that_22/7_exceeds_%CF%80) */
- Public variable declaration: `public real pi = 22/7.0`
- Using an external definition: `use real pi`


Initialization
--------------

When it exists, it consists of an expression followed by the sign `=` ("equals"): integer, real, pointer. Real entities can be initialized by integer expressions (implicit conversion). An initialization expression should be a literal if the variable is global.

[Strings](Lexical-Conventions#Strings) are (possibly) initialized as a non-null list of values without separators.

Examples:

- Integer (literal): `int i = 3`
- Integer (expression): `int i = j + 1`
- Real (literal): `real r = 3.2`
- Real (expression): `real r = i - 2.5 + f(3)`
- String (literal): `string s = "hello"`
- String (literals): `string s = "hello" "mum"`
- Pointer (literal): `[[[real]]] q = null`
- Pointer (expression): `[int] p = q + 1`
