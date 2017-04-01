XPL Reference Manual
====================

**XPL** is an imperative language and is intuitively presented in this manual. The language's basic characteristics are presented, such as [data types](Data-Types), [names manipulation](Names-Manipulation), [lexical conventions](#), [structure/syntax](#), [function specification](#), [instruction semantics](#), [expression semantics](#), and, finally, [a few examples](#).

Table of Contents
-----------------

<details>
  <summary><strong>Show/Hide</strong></summary>
  &nbsp;
  <ul>
    <a href="Data-Types"><li>1. Data Types</li></a>
    <a href="Names-Manipulation"><li>2. Names Manipulation</li></a>
    <ul>
      <li>2.1. Namespace and identifier visibility</li>
      <li>2.2. Variable validity</li>
    </ul>
    <li>3. Lexical Convetions</li>
    <ul>
      <li>3.1. Blank characters</li>
      <li>3.2. Comments</li>
      <li>3.3. Keywords</li>
      <li>3.4. Types</li>
      <li>3.5. Expression operators</li>
      <li>3.6. Delimiters and terminators</li>
      <li>3.7. Identifiers (names)</li>
      <li>3.8. Literals</li>
      <ul>
        <li>3.8.1. Integers</li>
        <li>3.8.2. Floating point reals</li>
        <li>3.8.3. Strings</li>
        <li>3.8.4. Pointers</li>
      </ul>
    </ul>
    <li>4. Syntax</li>
    <ul>
      <li>4.1. Types, identifiers, literals, and expression definitions</li>
      <li>4.2. Left-values</li>
      <li>4.3. Files</li>
      <li>4.4. Variable declarations</li>
      <li>4.5. Global symbuls</li>
      <li>4.6. Initialization</li>
    </ul>
    <li>5. Functions</li>
    <ul>
      <li>5.1. Declaração</li>
      <li>5.2. Invocation</li>
      <li>5.3. Body</li>
      <li>5.4. Main function and program execution</li>
    </ul>
    <li>6. Statements</li>
    <ul>
      <li>6.1. Blocks</li>
      <li>6.2. Conditional statement</li>
      <li>6.3. Iteration statement: while</li>
      <li>6.4. Iteration statement: sweep</li>
      <li>6.5. Termination statement: stop</li>
      <li>6.6. Continuation statement: next</li>
      <li>6.7. Return statement: return</li>
      <li>6.8. Expressions as statements and printing operations</li>
    </ul>
    <li>7. Expressions</li>
    <ul>
      <li>7.1. Primitive expressions</li>
      <ul>
        <li>7.1.1. Identifiers</li>
        <li>7.1.2. Reading</li>
        <li>7.1.3. Parenthesis</li>
      </ul>
      <li>7.2. Expressions as a result of operator evaluation</li>
      <ul>
        <li>7.2.1. Indexing</li>
        <li>7.2.2. Identity and symmetry</li>
        <li>7.2.3. Memory allocation</li>
        <li>7.2.4. <em>Address of</em> expression</li>
      </ul>
    </ul>
    <li>8. Examples</li>
  </ul>
</details>