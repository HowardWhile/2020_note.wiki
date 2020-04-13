# gcc

[TOC]

## gcc的環境

如果是要編譯出**燒錄檔(.hex)**的`gcc`，可以使用下列指令安裝

```powershell
choco install gcc-arm-embedded
arm-none-eabi-gcc -v 
```

如果是要編譯出windows用的**執行檔(.exe)**的`gcc`，可以使用下列指令安裝

```powershell
choco install mingw
gcc -v
```

一般都會搭配makefile來使用

```powershell
choco install make
```

---

## 怎麼從choco找出安裝的指令的環境

用`mingw`為例子

```powershell
choco uninstall mingw
choco install mingw
```

指令用到的東西會下載安裝到`C:\ProgramData\chocolatey\`

用下面的方法找出剛剛安裝的東西並複製出來

```powershell
# 用建立時間來找
C:\ProgramData\chocolatey\bin
# 用名稱來找
C:\ProgramData\chocolatey\lib
```







# [Home](./Home)