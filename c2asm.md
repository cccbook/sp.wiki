# 從 C 到組合語言

以 nand2tetris 的 hackCPU 組合語言為例！

## 指定敘述改寫為組合語言

```C
#include <stdio.h>

int main() {      // 組合語言
                  // @a
  int a = 3;      // M=3

  int b = 5;      // @b
                  // M=5
  int c = a + b;  // @a; D = M;          D = a
                  // @b; D=D+M;          D = a+b
                  // @c; M=D;            c = D

  printf("a=%d b=%d c=%d\n", a, b, c);
}
```

## WHILE 改寫為 goto

原始有 while 迴圈的版本如下：

```C
#include <stdio.h>

int sum(int n) {
  int s = 0;
  int i = 1;
// WHILE:
  while (i<=n) { // if (i>n) goto EXIT
    s = s + i;
    i = i + 1;
  }              // goto WHILE
// EXIT:
  return s;
}

int main() {
  int s10 = sum(10);
  printf("s10=%d\n", s10);
}

```

用 if + goto 取代 while 的版本

```C
#include <stdio.h>

int sum(int n) {
  int s = 0;           //          @s; M=0;
  int i = 1;           //          @i; M=1;
WHILE:                 // (WHILE)
  // while (i<=n) {
  s = s + i;           //          @i; D=M;         D=i
                       //          @s; D=D+M;       D=D+s
                       //          @s; M=D;         s=D
  i = i + 1;
  // }
  // i<=n   .... => i-n <=0
  if (i<=n) goto WHILE; //         @n; D=M;         D=n
                        //         @i; D=M-D;       D=i-D  D=i-n
                        //         @WHILE; 
                        //         D; JLE
  return s;
}

int main() {
  int s10 = sum(10);
  printf("s10=%d\n", s10);
}

```

## IF ELSE 改寫為 goto

高階 C 語言版

```C
#include <stdio.h>

int max(int a, int b) {
  int c;
  if (a > b)  
    c = a;
  else
    c = b;
  return c;
}

int main() {
  int m = max(3, 8);
  printf("m=%d\n", m);
}

```

用 goto 取代 ELSE 的版本

```C
#include <stdio.h>

int max(int a, int b) {
  int c;
  if (a <= b) goto ELSE;
  c = a;
  goto EXIT;
ELSE:
  c = b;
EXIT:
  return c;
}

int main() {
  int m = max(3, 8);
  printf("m=%d\n", m);
}
```