# 高階語言的語法 (BNF/EBNF)

## 簡易運算式語法

* https://github.com/cccbook/sp/tree/master/code/c/02-compiler/01-compileExp

```
E=T ([+-] T)*
T=F ([*/] F)*
F=Number | Id | '(' E ')'
```

## 詞彙語法描述

* [正規表達式](regexp)

```
String = ".*"
Number = [0-9]+
Id     = [A-Z_][A-Z0-9_]*
Char   = .
```

## 極簡 C 語言

```
F       = (E) | Number | Id
E       = F (op E)*
STMT    = WHILE | BLOCK | ASSIGN
ASSIGN  = id '=' E;
WHILE   = while (E) STMT
BLOCK   = { STMT* }
PROG    = STMT
```

## C0 語言

```
P        = ((E) | Number | Literal | ID) ([E] | (LIST<E>) | ++ | --)      // ID (LIST<E>)   == CALL
F        = (++ | -- | [*&+-~!])? P
E        = F (op F)*
WHILE    = while (E) STMT
IF       = if (E) STMT (else STMT)?
BLOCK    = { LIST<VAR> STMT* }
RETURN   = return E;
CALL(id) = id ( LIST<E> )
ASSIGN   = P (=E)?
DECL     = *? ASSIGN
STMT     = WHILE | IF | BLOCK | RETURN | VAR ; | ASSIGN;
VAR      = Type LIST<DECL>
PROG     = (INCLUDE | DECL | FUNCTION)*
INCLUDE  = #...>
FUNCTION = type id (PARAM_LIST) BLOCK
DECL     = type id (, id)* ;
```

