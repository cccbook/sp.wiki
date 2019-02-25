# 組合語言的函數呼叫


C 語言

```
z = mult(x, y)

...

int mult(int a, int b) { ... }

```

組合語言

```
使用暫存器傳遞參數            使用堆疊傳遞參數 1       使用堆疊傳遞參數 2

LD R1, x                     PUSH R1, x             PUSH R1, x
LD R2, y                     PUSH R2, y             PUSH R2, y
CALL mult                    CALL mult              CALL mult

mult:                    
// calculate R1 = R1*R2      POP R1, b              MOV FP, SP
                             POP R2, a              // access a by FP-2
// ....                                             // access b by FP-1
  RET
```

## Hack CPU 實作函數呼叫

```
使用暫存器傳遞參數
// LD R1, x
@x
D=M
@R1
M=D
// LD R2, y
@y
D=M
@R2
M=D
// CALL mult
@multNext
D=A
@SP
M=D
M=M+1

@mult
0; JMP
(multNext)

...

(mult)
// calculate R1 = R1*R2 

// RET
@multNext
0; JMP
```