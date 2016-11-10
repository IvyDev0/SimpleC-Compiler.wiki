I'm writing a compiler for a simple language like a much simplified C during this semester.
By studying the course Principles of Compilers, I've developed strong interest in understanding compiling processes and combining techniques with implementation.

I started from the books [flex&bison](https://www.safaribooksonline.com/library/view/flex-bison/9780596805418/) and [Compiler Construction using Flex and Bison](http://research.microsoft.com/en-us/um/people/rgal/ar_language/external/compiler.pdf), which are really helpful. I strongly recommand the first one as a grate lead to understand principles in flex and bison.

My implementation of this project is devided into four parts: (or more)
* Lexical Analysis
* Syntax Analysis
* Semantic Parsing
* Intermediate Code Generation

So far I've finished the second step to print the syntax tree.


Here's my present understanding of how it works in the first two steps:

![](https://cloud.githubusercontent.com/assets/16366840/20181730/4676cab2-a79a-11e6-926f-050017d72ce9.png)

(AST - Abstract Syntax Tree; ST - Symbol Table)

In the following third step, semantic rules will be defined, and bison parser will use AST and ST to compute the semantic values. 