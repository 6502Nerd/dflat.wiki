# Core language

## Statements
dflat statements are normally put in to memory for execution.  Where in memory to put them is based on line number order, and dflat executes statements in sequence of memory (and therefore by definition line number).  For example;
* `100 def_test()`
* `110  println "Hello world"`
* `120 enddef`

The above result in these lines being stored sequentially in memory.  Do delete a line simply type the line number without any code as per most BASICs. To edit a line, simply write new statements with the line number that needs replacing.

Entering statements from the command line with no line number will attempt to execute it immediately.

dflat is a tokenising language - any lines entered with or without line numbers are first pre-processed and only if no errors are found at this point will the statements be stored or executed.  This helps to speed up dflat (e.g. variables are tokenised as single byte look ups), although it does not mean runtime error will not be thrown by the language (e.g. dimensioning an array that is already dimensioned).

Multiple statements can be written on the same line, they need to be separated by ':' for example;
* `print "Hello":println "world"`

Comments can be inserted in to programs with the ';' symbol for example;
* `10 ;this is a comment`

When a comment is encountered, the rest of the line is ignored.  Not that currently, to put a comment after a statement, you first must indicate the current statement is done with the ':' symbol, for example:
* `10 println "Hello world":; Comment will be stored but ignored`

## Procedure definitions
Declare and close a procedure definition with;
* `def_XXX(...)`
* `enddef`

Where XXXX is the name of the procedure and ... represents any parameters.  The parameter list is a sequence of variables which will take on the value passed, after first having their value saved on the stack, except for those variables qualified by &, for example
* `def_test(a,&b)` defines a procedure called test, with two parameters - value of a is restored when the procedure is done, but not the value of b
* `enddef` procedure ends and control transfers to the next statement after the invocation

Procedures can return values too - through the `return` keyword;
* `100 def_add(a,b)`
* `110  return a+b`
* `120  println "Hi"`
* `140 enddef`

In the above example, see that the procedure does not print out 'Hi', but jumps to the `enddef` of the definition - effectively terminating the procedure at the point `return` is encountered.

## Conditional flow
As you would expect, dflat has the usual ability to test for conditions and execute one flow or another.  The options available are:
* `if <condition>'
* `else`
* `elif <condition>`
* 'endif'

dflat allows for multi-line and statement flows, by simply following these rules;
* if a condition is met then execute all statements until the corresponding else, elif or endif is found
* if a condition is not met then find the corresponding else or elif and if found, execute all statements until a corresponding elif or endif
* continue execution from the statement after endif
* here the term 'corresponding' refers to the same nesting level as conditional statements can be nested

Single line example;
* `100 if a>b:println "greater":else:println "not greater":endif`

Multiple line example;
* `200 if a>b`
* `210  println "greater"`
* `220 elif a<b`
* `230  println "less"`
* `240 else`
* `250  println "equal"`
* `260 endif`

## Data types
dflat recognises only two primitive data types (integer and string) and allows arrays of these types.  This is described in the language introduction, here will be described the language support to manipulate these data types.

### Numbers
All numbers are stored as 2 byte integers with a range of -32768 to 32767.  To convert numbers to text and vice-versa, use;
* `val(<string>)` tries to interpret the provided string literal or variable as a number and returns the result as an integer. If the string was garbage, the number returned is 0 - careful!
* `hex(<int>)` converts the supplied integer to a 4 digit hex string e.g. hex(16) returns "0010"

### Strings
All strings are treated a 1 byte arrays of characters with a zero terminator.  Space for strings must be allocated by dimensioning an appropriate arrary with a string variable name (i.e. a variable with '$' suffix), for example
* `dim a$[10]` declares a string called a$ with space for 9 characters plus zero terminator

Assigning a string uses the '=' operator as per integers.

Strings can be concatenated using the '+' operator e.g.
* `a$=b$+"hello"

Strings can be compared using <, <=, ==, >=, > operators.  Comparisons are done using the ASCII code of each character.

A single character string can be generated from an ASCII code with chr() for example;
* `a$=chr(65)' makes a$ contain 'A' (plus the zero terminator)

Substrings can be selected from a string e.g.
* 'left(<string>,<n:int>` returns the left 'n' characters as a string (i.e. with a zero terminator)
* 'right(<string>,<n:int>` returns the right 'n' characters
* 'mid(<string>,<s:int>,<n:int>' returns the substring starting at position 's' with 'n' characters

