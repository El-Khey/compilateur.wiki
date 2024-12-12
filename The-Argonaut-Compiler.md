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

The next stage of the compilation process is syntax analysis, which involves parsing the token stream to ensure that it conforms to the grammar of the Argonaut language. In our case, **Bison** (a parser generator based on yacc) is used to define the context-free grammar of Argonaut. The syntax analyzer checks if the token stream matches this grammar. 

```mermaid
graph LR
    A[Token Stream] --> B[Syntax Analysis]
    B --> C[Parse Tree]
```

For example, consider the following Argonaut code snippet:

```js
var x := 10;
```