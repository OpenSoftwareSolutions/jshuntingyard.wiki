
# Welcome to JSHuntingyard

## Stack Machines: RPN calculator
A very simple form of stack machine is a so-called RPN calculator. It is quite easy to understand and implement, and uses the same model that is used by most virtual machines. As such it's very useful to study such a device in order to learn more about how VMs and actual computers work.
### Infix Notation
When describing mathematical formulae, it is common to use infix notation. Infix means that the operator is in between the two operands.
For example:

    1 + 1

This notation has also been adopted by most popular programming languages1.

One of the downsides of infix notation is that certain expressions such as 1 + 2 * 3 are ambiguous and require special precedence rules and bracketing to be interpreted correctly.

Two alternate notations exist that do not have this limitation. Polish notation, which is known as prefix notation and — you guessed it — Reverse polish notation.
### Reverse Polish Notation
RPN stands for reverse polish notation. Another name for it is postfix notation. In simple terms, the operator comes after the operands.

For example:

    1 1 +

This may look backwards at first2, but it is so much easier to implement a calculator for it.
The previous example of 1 + 2 * 3 can be unambiguously represented as:

    2 3 * 1 +

The arity of + is fixed at 2: it takes exactly two arguments.
### Stack
It may not be obvious, but the algorithm for processing this stream of numbers and operations is based on a stack. There are two calculations happening. The first is 2 3 * which produces a result.

But that result is not just thrown away, it is stored on a stack, allowing the next operation to use that data, which is exactly what the ... 1 + does.
* A number just means push this number onto the stack.
* + means pop 2 elements from the stack, add them, push the result back.
* * does the same as + but for multiplication.

The symbols are instructions, the list above describes the instruction set.
## Stack Machines: Shunting-yard
The RPN calculator is quite easy to implement, but in order to use it, everything must be written backwards. 
Luckily, Dijkstra might have us covered with his shunting-yard algorithm, so that Re-gaining infix notation can be used.
### Precedence
Infix notation requires rules that define the precedence of operators. Going back to the example of the previous post, the expression:

    1 + 2 * 3

Is to be interpreted as:

    1 + (2 * 3)

Because the * operator has precedence over the + operator. It binds more strongly, the operator with the highest precedence groups its operands, enclosing them in invisible parentheses.
### Associativity
Another consideration is associativity1. Generally speaking, associativity defines the grouping of sub-expressions within the same level of precedence.

An example would be:

    1 + 2 + 3

Because + is associative, it can associate to the left and the right without changing the meaning or result.
Associating to the left:

    ((1 + 2) + 3)

Associating to the right:

    (1 + (2 + 3))

Both produce the same result: 6.
However, if we try the same with -, which is non-associative, it will not produce consistent results.
If we take the expression:

    3 - 2 - 1

Associating to the left:

    ((3 - 2) - 1)

Associating to the right:

    (3 - (2 - 1))

Left associativity produces 0, right associativity produces 2.
Conclusion: The correct associativity in this case is left, and the result we would expect is 0.
### Parentheses
In addition to the implicit grouping between terms and expressions there can also be explicit grouping through parentheses, that supersedes the two previous forms of grouping.

These must also be taken into account when interpreting an expression.
### Compilers
A compiler takes a high-level language and translates it into some sort of low-level machine code. Mathematical expressions are a subset of many high-level programming languages.

In 1960, the dutch computer scientist Edsger Dijkstra was working on a compiler for ALGOL60. Back then he referred to it as a "translator". When faced with the challenge of precedence, he came up with an algorithm for resolving the precedence of these expressions.

This algorithm is known as the shunting-yard algorithm.

What it does is translate an expression from infix notation to something that is easier to understand for a machine: Reverse-polish notation, or postfix notation.

What this means is that we can take an expression as an input, then use shunting-yard to compile that expression into RPN, and finally use the existing RPN calculator to run it!
### Shunting yard
The process starts with a set of input tokens, an empty stack for temporarily stashing tokens and an output queue for placing the output.

Based on pre-configured precedence and associativity rules, the tokens are shunted from infix to postfix in a very memory efficient way.
Read [the wikipedia page](http://en.wikipedia.org/wiki/Shunting-yard_algorithm) for a more thorough explanation.