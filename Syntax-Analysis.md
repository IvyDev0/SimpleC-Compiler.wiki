##Understaning The General Process

So far I've finished the second step, syntax analysis, to print the syntax tree and create symbol tables.

Here's my present understanding of how it works in the first two steps:

![](https://cloud.githubusercontent.com/assets/16366840/20181730/4676cab2-a79a-11e6-926f-050017d72ce9.png)

(AST - Abstract Syntax Tree; ST - Symbol Table)

AST & ST are totally different, and some authoritative samples constructed only one of them. However, for better semantic parsing and intermediate code generation, each node in my AST here has a pointer to somewhere in ST.

Which means, AST is for code structure only, and ST contains detailed information of every variable, array, function, and struct type. So during semantic parsing, AST and ST can work together.

##Design The Grammar for Simple C

- **terminal symbol**

Terminal symbols are defined in *scanner.l*:

```
TYPE        int|float
STRUCT      struct
RETURN      return
IF          if
ELSE        else
WHILE       while
PLUS        \+
MINUS       \-
OCT			[0][1-7]+[0-7]*
HEX			[0][Xx][0-9A-Fa-f]*
INTEGER     [1-9]+[0-9]*|0 
FLOAT       [0-9]+\.[0-9]*  
ID          [a-z_A-Z][a-zA-Z_0-9]*
SPACE       [ \t\r]*
EOL         \n
SEMI        ;
COMMA       ,
ASSIGNOP    =
RELOP       >|<|>=|<=|==|!=
STAR        \*
DIV         \/
AND         &&
OR          \|\|
DOT         \.
NOT         !
LP          \(
RP          \)
LB          \[
RB          \]
LC          \{
RC          \}    
```



- productions

First comes the definition part.
  

*Program*: initial syntax unit

*ExtDefList*: 0 or more *ExtDef*

``` c
Program -> ExtDefList
    
ExtDefList -> ExtDef ExtDefList 
ExtDefList -> ε
```

*ExtDef*: a definition of a global variable / struct / function 

*Specifire*: the type

*FunDec*: head of a function

*Compst*: the comtent in a function, represents a pair of brace and the statements in them

*VarDec*: a global variable

``` c
ExtDef -> Specifire ExtDecList SEMI     
ExtDef -> Specifire SEMI // especially for struct, also legal for int: ‘int;’
ExtDef -> Specifire FunDec Compst   
```




Then here are the contents of *Specifier*.

*StructSpecifier*: the basic form of a struct

```  c
Specifier -> TYPE 
Specifier -> StructSpecifier
    
StructSpecifier -> STRUCT OptTag LC DefList RC 
StructSpecifier -> STRUCT 

OptTag -> ID 
OptTag -> ε
    
Tag -> ID 
```




The contents of declarators.


```c
VarDec -> ID 
VarDec -> VarDec LB INTEGER RB // e.g. a element in an array: a[1][1]
    
FunDec -> ID LP VarList RP // head of a function: f(int a, int b)
FunDec -> ID LP RP 
    
VarList -> ParamDec COMMA VarList 
VarList -> ParamDec 
  
ParamDec -> Specifire VarDec
```




The statement.

``` c
Compst -> LC DefList StmtList RC // a block of code in a pair of brace
  
StmtList -> Stmt StmtList
StmtList -> ε
    
Stmt -> Exp SEMI // Exp: expression
Stmt -> Compst 
Stmt -> RETURN Exp SEMI 
Stmt -> IF LP Exp RP Stmt ELSE Stmt 
Stmt -> IF LP Exp RP Stmt
Stmt -> WHILE LP Exp RP Stmt 
```


Local Definitions & Expressions.
``` c
DefList -> Def DefList
DefList -> ε
    
Def -> Specifire DecList SEMI 
    
DecList -> Dec 
DecList -> Dec COMMA DecList 

Dec -> VarDec 
Dec -> VarDec ASSIGNOP Exp

Exp -> Exp ASSIGNOP Exp
Exp -> Exp AND Exp
Exp -> Exp OR Exp
Exp -> Exp RELOP Exp
Exp -> Exp PLUS Exp
Exp -> Exp MINUS Exp
Exp -> Exp STAR Exp
Exp -> Exp DIV Exp
Exp -> LP Exp RP
Exp -> MINUS Exp 
Exp -> NOT Exp 
Exp -> ID LP Args RP
Exp -> ID LP RP 
Exp -> Exp LB Exp RB 
Exp -> Exp DOT ID 
Exp -> ID 
Exp -> INTEGER 
Exp -> FLOAT

Args -> Exp COMMA Args 
Args -> Exp
```


## Design The Parse Generator

As for the preliminary implement,  the [Bison Lecture](http://web.eecs.utk.edu/~bvz/teaching/cs461Sp11/notes/bison/) is pretty helpful.

The points I mainly worked on about bison are **conflict solution** and **error recovery**.

#### About **conflict solution**:

Here's my associativity definitions in *parser.y*:

```c
%nonassoc LOWER_THAN_ELSE
%nonassoc ELSE
%right ASSIGNOP
%left OR
%left AND
%left RELOP
%left PLUS MINUS
%left STAR DIV
%right NOT 
%left LP RP LB RB DOT
```

**note**: 

- they are listed in **ascending** order according to precedence
- `%nonassoc` declares the operators which are non-associative, here is used to deal with the following conflict:

```c
Stmt:IF LP Exp RP Stmt · ELSE Stmt 
	|IF LP Exp RP Stmt ·
// when the pointer of parser is at '·', these two rules will raise a reduce/shift conflict
```

By declaring the precedence of the token to shift (`ELSE`) is **higher** than the precedence of the rule to reduce, we can tell bison how to solve this conflict.

So that's why we need a pseudo token (`LOWER_THAN_ELSE`) and  `%prec`  to assign the  precedence for a rule:

```c
%nonassoc LOWER_THAN_ELSE
%nonassoc ELSE
  
Stmt:IF LP Exp RP Stmt %prec LOWER_THAN_ELSE
    |IF LP Exp RP Stmt ELSE Stmt
```

* bison can tell you all the conflict in grammar in the file *name.output*, by command `bison -d -v <name>.y`

Before I use the conflict solution above, I got the message `parser.y: 1 reduce/shift conflict` , then I check my *parser.output*, and found:

```
state 108

   29 Stmt: IF LP Exp RP Stmt .
   30     | IF LP Exp RP Stmt . ELSE Stmt

    ELSE  shift, and go to state 111

    ELSE      [reduce using rule 29 (Stmt)]
    $default  reduce using rule 29 (Stmt)
```

So '.' here is just the pointer. It's clearly showned a reduce/shift conflict when reading  `ELSE`.

(P.S. I really like the *.output* file because it contains each state so clearly that reminds me of the . It's pretty long, but you can find the conflict quickly simply by **search the token '['** )

* A summary of how to deal with ambiguities and conflicts in bison:

> Find the shift/reduce error in name.output.
>
> Identify the reduce rule.
>
> Identify the relevant shift rule(s).
>
> See where the reduce rule will reduce back to.
>
> With this much information, you should be able to identify the token stream lead-ing up to the conflict.

   
<br />
<br />  
   
    

Finally, here's a result of the printed AST of some code:

```CQL
int inc()
{
    int i=1;
    t1=0x12A;
    t2=012;
}
```

![](https://cloud.githubusercontent.com/assets/16366840/20235786/6317ce1c-a8d7-11e6-8c68-40dd28025e54.png)

Now I'm working on error recovery, and then will move on the third step.

In the following third step, semantic rules will be defined, and bison parser will use AST and ST to compute the semantic values. 




