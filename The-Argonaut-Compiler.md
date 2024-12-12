## The Argonaut Compiler

The **Argonaut Compiler** is responsible for translating source code written in the Argonaut language into an intermediate form that can be executed on the Argonaut Virtual Machine. The compilation process involves several distinct stages that ensure the code is syntactically correct, semantically valid, and ready for execution. Below is an overview of these stages.

### Compilation Stages

```mermaid
graph LR
    A[Lexical Analysis] --> B[Syntax Analysis]
    B --> C[Semantic Analysis]
    C --> D[Code Generation]
```

The diagram above illustrates the flow of the Argonaut compiler. Each stage of the compilation process plays a critical role in ensuring that the source code is correctly transformed into an intermediate form. The process starts with lexical analysis, moves through syntax and semantic analysis, and concludes with the generation of intermediate code ready for execution on the Argonaut Virtual Machine.


### Lexical Analysis

The first stage of the compilation process is lexical analysis, which involves breaking the source code into tokens. These tokens represent the smallest units of the language, such as keywords, identifiers, literals, and operators. The lexical analyzer scans the source code character by character, identifying and categorizing each token based on predefined rules. The resulting token stream is then passed to the next stage for further processing.

```mermaid	
graph LR
    A[Source Code] --> B[Lexical Analysis]
    B --> C[Token Stream]
```

For example, consider the following Argonaut code snippet:

```js
var x := 10;
```

The lexical analyzer would break this code into the following tokens:

- Keyword: `var`
- Identifier: `x`
- Operator: `:=`
- Literal: `10`

The resulting token stream would be:

```
var, x, :=, 10, ;
```

All of these tokens are defined inside the lexer file `src/lexer/lexer.l`.
Here is an example of a token definition:

```c
"var"                           { error.column += yyleng; return VARIABLE; }
"proc"                          { error.column += yyleng; return PROCEDURE; }
"func"                          { error.column += yyleng; return FUNCTION; }
```

This first step also involves storing the lexemes in the **Lexeme Table** for later reference during the compilation process. The **Lexeme Table** is a data structure that stores all the lexemes (identifiers, strings, etc.) found in the source code. It facilitates efficient lexeme insertion, retrieval, and collision handling.

For each lexeme found, our lexer insert it into the **Lexeme Table**. For example the identifiers are inserted thanks to our lexical rules:

```c
{letter}+({letter}|{number}|"_"|"-")* {
    yylval.lexicographic_index = insert_lexeme(yytext);
    error.column += yyleng;
    return IDENTIFIER;
}
```


> [!NOTE]\
> For more details on how lexemes are managed and stored, refer to the [Lexeme Table](https://github.com/El-Khey/compilateur/wiki/Symbol-Table#lexeme-table) documentation.


### Syntax Analysis

The next stage of the compilation process is syntax analysis, which involves parsing the token stream to ensure that it conforms to the grammar of the Argonaut language. In our case, **Bison** ([learn about bison](https://thiagoh.github.io/bison/)) is used to define the grammar of Argonaut. 


We define the grammar rules in the `src/parser/grammar.y` file. Here is an example of a rule:

```ts
variable_declaration: VARIABLE IDENTIFIER TWO_POINTS type SEMICOLON { 
                        declaration_variable_start($2, $4);
                        $$ = construct_node(A_VARIABLE_DECLARATION, $2, find_declaration_index($4));
                    }
;
```

The rules defined in the grammar file specify the structure of valid Argonaut programs. The parser uses these rules to build an abstract syntax tree (AST) that represents the program's structure and fill the **Symbol Tables** with the necessary information.

```mermaid
graph LR
    A[Token Stream] --> B[Syntax Analysis]
    B --> C[Abstract Syntax Tree]
    B --> E[Symbol Tables]
    C --> D[Semantic Analysis]
```

During the Syntax Analysis phase, the parser constructs the AST by following the grammar rules and checks for syntax errors. But it also checks for semantic errors, such as type mismatches, undeclared variables, and other issues that cannot be detected during lexical analysis.

> [!NOTE]\
> For more details on how the Symbol Tables are managed and stored, refer to the [Symbol Tables](https://github.com/El-Khey/compilateur/wiki/Symbol-Table) documentation.\
> For more details on how the AST is constructed, refer to the [Abstract Syntax Tree](https://github.com/El-Khey/compilateur/wiki/Abstract-Syntax-Tree) documentation.