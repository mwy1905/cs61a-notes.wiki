## Basic elements in Python
### Statements
### Expressions  
**Primitive expression**, one example is a number.  
`>>> 42`  
`42`  
Then expressions representing numbers can be combined with mathematic operators to form a **compound expression**.  
`>>> -1 - 1`  
`-2` or  
`>>> 1/2 + 1/4 + 1/8`  
The compound expression uses *operator* (e.g., + - * /) and *operands* (numbers).  
The most important compound expression is a **call expression**, which applies a function to some arguments.  
`>>> max(7.5, 9.5)`  
`9.5`  
Python is powerful because it organizes the functions and other quantities into *modules*, which together comprises the *python library*. For example the *math* module provides a variety of mathematical functions.  
`>>> from math import sqrt`  
`>>> sqrt(256)`  
`>>> 16.0`  
The [Python 3 Library Docs](https://docs.python.org/3/library/index.html) list functions defined by each module.  

### Environments
Environments consists of a sequence of frames. And each frame contains bindings, each of which associates a name to a value.
### Functions
**Designing** of function requests: each function does exactly one job; don't repeat your self; functions should be defined generally.<br />
**Docstrings** is used to explain the usage of python function.<br/>
**Doctests:** Python provides a convenient method for placing simple tests directly in the docstring of a function. <br/>
**Conditional Statement** <br/>
`if <expression>:
    <suite>
elif <expression>:
    <suite>
else:
    <suite>`<br/>
**Iteration**<br />
`while <expression>:
    <suite>` <br />
`def sum_naturals(n):<br/>
        """Return the sum of the first n natural numbers.
        >>> sum_naturals(10)
        55
        >>> sum_naturals(100)
        5050
        """
        total, k = 0, 1
        while k <= n:
            total, k = total + k, k + 1
        return total`

`def sum_naturals(n):<br />
        """Return the sum of the first n natural numbers.`
        `>>> sum_naturals(10)`
        `55`
        `>>> sum_naturals(100)`
        `5050`
        `"""`
        `total, k = 0, 1`
        `while k <= n:`
            `total, k = total + k, k + 1`
        `return total`<br/>
**Higher-Order Functions**<br/>
*Functions as Input*, *Functions as general method*, *Functions as returned values*, *Nested functions*. <br/>
**Recursive Functions:** A functions is called recursive if in the body of the function itself is called.<br/>
*Normal recursive function*, *Mutual recursive function* and *Tree recursive function*.

1. Objects
1. Interpreters

### Errors
Test incrementally, isolate errors, check your assumptions, consult others.

