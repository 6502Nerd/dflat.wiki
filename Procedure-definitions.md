# Introduction to procedures
In dflat all executable code has to be inside a procedure definition.  A procedure definition is started by `def_XXXX()` where XXXX is the name of the procedure, with optional parameters inside the brackets.  The procedure is ended by the `enddef` keyword.

To invoke a procedure, use `_XXXX()` where XXXX is the name of the procedure and parameters are passed in the brackets, matching the definition signature.

Example:
* `100 def_test()`
* `110  println "Hello world"`
* `120 enddef`

## Parameters
To pass parameters, the definition must declare the name and type of the parameters to be passed, with empty brackets indicating no parameters are accepted.

Example:
* `100 def_test(a,b,c$)`
* `110  println a+b,c$`
* `120 enddef`

When the above is invoked by for example; _test(1,2,"Hello world") the parameter variables in the definition take on the values passed.
