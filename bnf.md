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

## 