Names ([identifiers](Expressions#identifiers)) are variables and functions. In the following items, the term *entity* is used to designate them indiscriminately, doing so specifically when the descritption is valid for a subset.


### Namespace and identifier visibility

The global namespace is unique, meaning that a name to designate an entity in a given context can not be used to designate others (even if they're of a different nature).

Identifiers are visible since they're declared up until the end of the scope: file (global) or function (local). The reuse of an identifier in an inner scope overrides declarations in an outer scope: local redeclaration can override globals up until the end of a function's body. It is possible to use global symbols in a function's scope, but impossible to define them. (see [global symboles](Grammar#global-symbols)).


### Variable validity

Global entities (declared outside of any function), are available during the entire program's execution. Variables local to a function are only available during its execution. Formal arguments are only valid when the function's active.


### Lexical conventions

For each group of lexical elements (*tokens*), only the longest sequence of characters that makes up a valid element is considered.


### Blank characters

Considered to be separators, they don't represent any lexical element: **line feed** ASCII LF (**0x0A**, **\n**), **carriage return** ASCII CR (**0x0D**, `\r`), **space** ASCII SP (**0x20**, `˽`), and **horizontal tab** ASCII HT (**0x09**, `\t`).


### Comments

There are two types of comments, the two of which also function as separating elements.

- **explicative** -- start with `//` and end at the end of the line, and;
- **operational** -- start with `/*` and end with `*/`, which can be nested.

If the beginning sequences are a part of a string literal, they don't start a comment (see [string](#strings) definition).


### Keywords

The following words are reserved and do not constitute identifiers (should be written **exactly** as indicated):

- Literals: `int`, `real`, `string`, `null`
- Function: `procedure` (see [functions](Functions))
- Scope: `public`, `use`
- Conditional: `if`, `elsif`, `else`
- Iteration: `while`, `sweep`
- Other control statements: `next`, `stop`, `return`


### Types

The following lexical elements designate types in declarations (see [grammar](Grammar)): `int` (integer), `real` (real), `string` (string).

The types that correspond to pointers wrapped around by `[` and `]` (see [grammar](Grammar)).


### Expression operators

Operators are lexical elements showed in the [expressions' definitions](Expressions).


### Delimiters and terminators

The following elements are considered to be delimiters/terminators: `,` (comma), `;` (semi-colon), `!` and `!!` (printing operations), and `(` and `)` (expression delimiters).


### Identifiers (names)

Can start with a letter or _ (underscore), followed by 0 (zero) or more letters, digits or _ (underscore). Names are case-sensitive and their length is unlimited.


### Literals

Notation for constant values of some of the language's types (do not mistake them for constants, i.e., identifiers that designate elements which the value can not be changed throughout the execution of a program).


#### Integers

An integer literal is a non-negative number. Negative numbers are built by the application through the usage of the unary negation (`-`) on a positive literal.

Decimal integer literals are made up of sequences of 1 (one) or more digits from `0` to `9`, where the first digit can not be a `0` (zero), except for the number 0 (zero). In this case, it is composed of the digit `0` (zero) (in any base).

Hexadecimal integer literals always start with the sequence `0x`, followed by one or more digits from `0` to `9` or the letters from `a` to `f` (case-insensitive). The letters from a to f represent the values from 10 to 15 respectively. Example: `0x07` (the number 7).

If the integer literal can not be represented due to architecture limitations, due to an overflow, a lexical error should be generated.


#### Floating point reals

Real literals are expressed just like in C.

A literal without a `.` (decimal point) or exponencial part is of type integer.

Examples: `3.14`, `1E3` = 1000 (integer represented in floating point), `12.34e-24` = 12.34 × 10⁻²⁴


#### Strings

\**Coming Soon*\*


#### Pointers

The only admissible pointer literal is the null pointer and is indicated by the keyword `null`.