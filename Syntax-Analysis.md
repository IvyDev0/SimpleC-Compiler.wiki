So far I've finished the second step, syntax analysis, to print the syntax tree and create symbol tables.

Here's my present understanding of how it works in the first two steps:

![](https://cloud.githubusercontent.com/assets/16366840/20181730/4676cab2-a79a-11e6-926f-050017d72ce9.png)

(AST - Abstract Syntax Tree; ST - Symbol Table)


Here's my printed AST:

![](https://cloud.githubusercontent.com/assets/16366840/20235786/6317ce1c-a8d7-11e6-8c68-40dd28025e54.png)

In the following third step, semantic rules will be defined, and bison parser will use AST and ST to compute the semantic values. 