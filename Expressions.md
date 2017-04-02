An expression is an algebraic representation of an amount: every expression has
a type and returns a value.

There are primitive expressions and expressions that are a result of the
[evaluation of operators]().

The table below shows the relative precedences of operators: it is the same for
operators in the same line and the following lines have less priority than the
ones before. Most of the operators adhere to the C language's semantic (except
when explicitly indicated otherwise). Like C, boolean values are `0` (zero)
(false value), and different from zero (true value).

|           Type | Operators     | Associativity   | Operands                  | Semantic |
|---------------:|---------------|-----------------|---------------------------|----------|
|        primary | **()[]**      | Non associative | -                         |          |
|          unary | **+-?**       | Non associative | -                         |          |
| multiplicative | **\*/%**      | Left            | Integers, reals           | C        |
|       additive | **+-**        | Left            | Integers, reals, pointers | C        |
|    comparative | **< > <= >=** | Left            | Integers, reals           | C        |
|       equality | **== !=**     | Left            | Integers, reals, pointers | C        |
|  logical *not* | **~**         | Non associative | Integers                  | C        |
|  logical *and* | **&**         | Left            | Integers                  | C        |
|   logical *or* | **|**         | Left            | Integers                  | C        |
|     assignment | **=**         | Right           | All types                 |          |

Primitive expressions
---------------------

See [Literal expressions](Lexical-Conventions#literals) and
[function invocations](Functions#invocation), previsouly documented.

### Identifiers

An identifier is an expression if it has been declared. An identifier can denote
a variable or a constant.

An identifier is the simplest case of a [*left-value*](Syntax#left-value). In
other words, it is an entity that can be used on the left side of an assignment.
A function's return value is defined by a special *left-value* (also see
definitions regarding a [function's body](Functions#body)).