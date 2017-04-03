XPL Reference Manual
====================

**XPL** is an imperative language and is intuitively presented in this manual. The language's basic characteristics are presented, such as [data types](Data-Types), [names manipulation](Names-Manipulation), [lexical conventions](Lexical-Conventions), [structure/syntax](Syntax), [function specification](Functions), [instruction semantics](Statements), [expression semantics](Expressions), and, finally, [a few examples](Examples).

Table of Contents
-----------------

<details>
  <summary><strong>Show/Hide</strong></summary>
  &nbsp;
  <ul>
    <li><a href="Data-Types">1 Data Types</a></li>
    <li><a href="Names-Manipulation">2 Names Manipulation</a></li>
    <ul>
      <li>
        <a href="Names-Manipulation#namespace-and-identifier-scope">
          2.1 Namespace and identifier scope
        </a>
      </li>
      <li>
        <a href="Names-Manipulation#variable-validity">
          2.2 Variable validity
        </a>
      </li>
    </ul>
    <li><a href="Lexical-Conventions">3 Lexical Convetions</a></li>
    <ul>
      <li>
        <a href="Lexical-Conventions#blank-characters">
          3.1 Blank characters
        </a>
      </li>
      <li><a href="Lexical-Conventions#comments">3.2 Comments</a></li>
      <li><a href="Lexical-Conventions#keywords">3.3 Keywords</a></li>
      <li><a href="Lexical-Conventions#types">3.4 Types</a></li>
      <li>
        <a href="Lexical-Conventions#expression-operators">
          3.5 Expression operators
        </a>
      </li>
      <li>
        <a href="Lexical-Conventions#delimiters-and-terminators">
          3.6 Delimiters and terminators
        </a>
      </li>
      <li>
        <a href="Lexical-Conventions#identifiers-names">
          3.7 Identifiers (names)
        </a>
      </li>
      <li><a href="Lexical-Conventions#literals">3.8 Literals</a></li>
      <ul>
        <li><a href="Lexical-Conventions#integers">3.8.1 Integers</a></li>
        <li>
          <a href="Lexical-Conventions#floating-point-reals">
            3.8.2 Floating point reals
          </a>
        </li>
        <li><a href="Lexical-Conventions#strings">3.8.3 Strings</a></li>
        <li><a href="Lexical-Conventions#pointers">3.8.4 Pointers</a></li>
      </ul>
    </ul>
    <li><a href="Syntax">4 Syntax</a></li>
    <ul>
      <li>
        <a href="Syntax#types-identifiers-literals-and-expression-definitions">
          4.1 Types, identifiers, literals, and expression definitions
        </a>
      </li>
      <li><a href="Syntax#left-values">4.2 Left-values</a></li>
      <li><a href="Syntax#files">4.3 Files</a></li>
      <li>
        <a href="Syntax#variable-declarations">
          4.4 Variable declarations
        </a>
      </li>
      <li><a href="Syntax#global-symbols">4.5 Global symbols</a></li>
      <li><a href="Syntax#initialization">4.6 Initialization</a></li>
    </ul>
    <li><a href="Functions">5 Functions</a></li>
    <ul>
      <li><a href="Functions#declaration">5.1 Declaração</a></li>
      <li><a href="Functions#invocation">5.2 Invocation</a></li>
      <li><a href="Functions#body">5.3 Body</a></li>
      <li>
        <a href="Functions#main-function-and-program-execution">
          5.4 Main function and program execution
        </a>
      </li>
    </ul>
    <li><a href="Statements">6 Statements</a></li>
    <ul>
      <li><a href="Statements#blocks">6.1 Blocks</a></li>
      <li>
        <a href="Statements#conditional-statement">
          6.2 Conditional statement
        </a>
      </li>
      <li>
        <a href="Statements#iteration-statement-while">
          6.3 Iteration statement: while
        </a>
      </li>
      <li>
        <a href="Statements#iteration-statement-sweep">
          6.4 Iteration statement: sweep
        </a>
      </li>
      <li>
        <a href="Statements#termination-statement-stop">
          6.5 Termination statement: stop
        </a>
      </li>
      <li>
        <a href="Statements#continuation-statement-next">
          6.6 Continuation statement: next
        </a>
      </li>
      <li>
        <a href="Statements#return-statement-return">
          6.7 Return statement: return
        </a>
      </li>
      <li>
        <a href="Statements#expressions-as-statements-and-printing-operations">
          6.8 Expressions as statements and printing operations
        </a>
      </li>
    </ul>
    <li><a href="Expressions">7 Expressions</a></li>
    <ul>
      <li>
        <a href="Expressions#primitive-expressions">
          7.1 Primitive expressions
        </a>
      </li>
      <ul>
        <li><a href="Expressions#identifiers">7.1.1 Identifiers</a></li>
        <li><a href="Expressions#reading">7.1.2 Reading</a></li>
        <li><a href="Expressions#parenthesis">7.1.3 Parenthesis</a></li>
      </ul>
      <li>
        <a href="Expressions#expressions-as-a-result-of-operator-evaluation">
          7.2 Expressions as a result of operator evaluation
        </a>
      </li>
      <ul>
        <li><a href="Expressions#indexing">7.2.1 Indexing</a></li>
        <li>
          <a href="Expressions#identity-and-symmetry">
            7.2.2 Identity and symmetry
          </a>
        </li>
        <li>
          <a href="Expressions#memory-allocation">
            7.2.3 Memory allocation
          </a>
        </li>
        <li>
          <a href="Expressions#address-of-expression">
            7.2.4 <em>Address of</em> expression
          </a>
        </li>
      </ul>
    </ul>
    <li><a href="Examples">8 Examples</a></li>
  </ul>
</details>