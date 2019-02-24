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

## 包含 while 的語法

```
PROG    = STMT
STMT    = WHILE | BLOCK | ASSIGN
WHILE   = while (E) STMT
BLOCK   = { STMT* }
ASSIGN  = id '=' E;
E       = F (op E)*
F       = (E) | Number | Id
```

## C0 語言

```
PROG     = (INCLUDE | DECL | FUNCTION)*
INCLUDE  = #...>
DECL     = *? ASSIGN
FUNCTION = type id (PARAM_LIST) BLOCK
STMT     = WHILE | IF | BLOCK | RETURN | VAR ; | ASSIGN;
WHILE    = while (E) STMT
IF       = if (E) STMT (else STMT)?
BLOCK    = { LIST<VAR> STMT* }
RETURN   = return E;
ASSIGN   = P (=E)?
CALL(id) = id ( LIST<E> )
VAR      = Type LIST<DECL>
E        = F (op F)*
F        = (++ | -- | [*&+-~!])? P
P        = ((E) | Number | Literal | ID) ([E] | (LIST<E>) | ++ | --)      // ID (LIST<E>)   == CALL(id)
```

