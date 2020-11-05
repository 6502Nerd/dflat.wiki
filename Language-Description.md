# Overview
dflat has a simple BASIC-like structure which takes inspiration from BASIC dialects on machines such as BBC, Atari and Oric, with some Pascal and C parts thrown in.
A big difference from BASIC is that dflat is procedural - all executed statements have to be inside a procedure definition. In addition, dflat provides structured flow control and no support for GOTO or GOSUB like all BASICs from the early 80s.
But you will still see line numbers - why? Line numbers in dflat are used to order statements in memory, just like in regular BASIC.

# Example
Best to show the dflat approach with a simple and time honoured example of Hello World..

`100 def_hello()`

`110  println "Hello, world"`

`120 enddef`

So what's going on here is;
* Line 100 defines a procedure called _hello which takes no parameters (parameters and variables we'll cover later)
* Line 110 prints a string literal followed by a new line
* Line 120 indicates the end of a definition

To invoke this routine, from the command line, one types `_hello()` (notice no line number) which will result in the message being printed. Notice the use of the underscore character; all user procedure names in dflat must have start with this.

Also note that dflat is case sensitive so `_hello` is different to `_Hello`

# The BASICs
Ok, let's get the core language principles explained, then the next page(s) will explain the detail and then the features.
## Line numbers
As seen from the example, dflat needs line numbers to order program statements, but that all - they cannot be referred to. From the command line, typing a line number then a program line will store that line in the expected order. And like BASIC, a program line entered without a line number will be executed immediately, as per the example above.
## Data types
There are three types of data in dflat; integers, characters, and strings;
### Integers
dflat uses 2 byte signed integers as its core number format, which means numbers are in the range -32768 to +32767.  Integer constants can be expressed in decimal, hex or binary format using C style syntax e.g. the follow all are the same number;
* `15` (decimal)
* `0xf` (hex)
* `0xb1111` (binary)

The following expression operators are available on integers in order of precedence (where equal, always evaluated left->right);
* `()` : brackets
* `*  / \` : multiply, divide, modulus
* `+  -` : addition, subtraction
* `and  or` : boolean AND, OR

## Variables
dflat has two types of variable; integers and strings, with arrays of either type being allowed.

Variables names are case sensitive and start with a letter then any number of letters and numbers.  Variables don't have to declared before first use.

### Integer variables
The default type of a variable is integer