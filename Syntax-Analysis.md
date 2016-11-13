So far I've finished the second step, syntax analysis, to print the syntax tree and create symbol tables.

Here's my present understanding of how it works in the first two steps:

![](https://cloud.githubusercontent.com/assets/16366840/20181730/4676cab2-a79a-11e6-926f-050017d72ce9.png)

(AST - Abstract Syntax Tree; ST - Symbol Table)

AST & ST are totally different, and some authoritative samples constructed only one of them. However, for better semantic parsing and intermediate code generation, each node in my AST here has a pointer to somewhere in ST.

Which means, AST is for code structure only, and ST contains detailed information of every variable, array, function, and struct type. So during semantic parsing, AST and ST can work together.



Here's my printed AST:

![](https://cloud.githubusercontent.com/assets/16366840/20235786/6317ce1c-a8d7-11e6-8c68-40dd28025e54.png)

In the following third step, semantic rules will be defined, and bison parser will use AST and ST to compute the semantic values. 