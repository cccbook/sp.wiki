# HackCPU 延伸指令集

## 基本運算延伸

```
D << AM // 左移
D >> AM // 右移
D * AM // 乘法
D / AM // 除法
D % AM // 餘數
D < AM // 小於
D <= AM // 小於或等於
D > AM // 大於
D >= AM // 大於或等於
D == AM // 等於
D != AM // 不等於
D ^ AM // xor
```

## 軟體中斷延伸

```
// 列印功能
iput = @0;swi // 印出整數 
cput = @1;swi // 印出字元
sput = @%s;D=A;@3;swi // 印出字串

// 浮點數功能
fput = @18;swi
fset = @%s;D=A;@16;swi 
fadd = @%s;D=A;@19;swi 
fsub = @%s;D=A;@20;swi 
fmul = @%s;D=A;@21;swi 
fdiv = @%s;D=A;@22;swi 
```

延伸版的 HackCPU 浮點數 f 被映射到位址 m[24577..24578]，以 32 位元浮點數表示，緊接在鍵盤暫存器的後面。

所以我們可以用 @24577; D=M 取得 f 的前 16bit，然後用  @24578; D=M  取得 f 的後 16bit。(如果有需要的話！)
