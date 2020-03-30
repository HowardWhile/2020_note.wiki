# makefile

[TOC]

## GCC怎麼編譯出可以執行的 .exe

### 架設環境

首先要獲取gcc的指令

```powershell
choco install mingw
```

這樣在終端機打`gcc` `g++`就會有反應了

---

### 間單的編譯

```C
//main.c
#include <stdio.h>
#include <time.h>

int main(void)
{
    int fps_count = 0;
    int last_time = clock();

    while(1)
    {
        fps_count++;
        if(clock() - last_time >= 1000)
        {
            printf("%d hello world fps: %d\r\n", clock(), fps_count);
            last_time = clock();
            fps_count = 0;
        }
    }
    return 0;
}
```

在.c檔的資料夾路徑打開終端機輸入

```powershell
gcc main.c
```

就會跑出`a.exe`

![image-20200330111429597](pic/makefile/image-20200330111429597.png)

---

如果是c++的內容則使用g++編譯

```c++
//main.cpp
#include <iostream>
#include <time.h>

int main(void)
{
    int fps_count = 0;
    int last_time = clock();

    while(1)
    {
        fps_count++;
        if(clock() - last_time >= 1000)
        {           
			std::cout<< clock() <<" hello world fps: "<< fps_count << std::endl;
            last_time = clock();
            fps_count = 0;
        }
    }
    return 0;
}
```

```powershell
g++ main.cpp
```

---

### 更多檔案的編譯

```c++
// main.cpp
#include "my_math.h"

#include <stdio.h>
#include <time.h>

int main(void)
{
    int fps_count = 0;
    int last_time = clock();

    while(1)
    {
        fps_count++;
        if(clock() - last_time >= 1000)
        {           
            printf("[%d ms] hello world fps: %d \r\n", clock(), fps_count);
            printf("add result %d \r\n", add(clock(), 12345));
            last_time = clock();
            fps_count = 0;
        }
    }
    return 0;
}

// my_math.h
short add(short a, short b);
int add(int a, int b);
float add(float a, float b);
double add(double a, double b);

// my_math.cpp
#include "my_math.h"
short add(short a, short b){return a + b;}
int add(int a, int b){return a + b;}
float add(float a, float b){return a + b;}
double add(double a, double b){return a + b;}
```

開啟終端機輸入指令編譯

```powershell
g++ main.cpp my_math.cpp
```

![image-20200330114644500](pic/makefile/image-20200330114644500.png)

---

### 有關檔案內容的保密

如果演算法內容的原始碼，不想讓人可以輕易看到寫法，可以這樣子做：

```powershell
g++ -c my_math.cpp
```

這樣會編譯出 `my_math.o`

編譯執行檔時只要輸入

```powershell
g++ main.cpp my_math.o
```

不需要`my_math.cpp`也可以編譯出執行檔

還是需要.h

# [Home](./Home)