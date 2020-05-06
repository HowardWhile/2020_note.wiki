# Windows Driver

[TOC]

## 0. 從零開始

https://eeepage.info/windows-driver-notes/

### 先架環境

https://eeepage.info/windows-env/

![image-20200505101419457](pic/windows_driver/image-20200505101419457.png)

圖片內超連結

https://developer.microsoft.com/zh-tw/windows/downloads/

https://developer.microsoft.com/zh-tw/windows/downloads/sdk-archive/

https://docs.microsoft.com/zh-tw/windows-hardware/drivers/download-the-wdk

## 1. Hello World Driver

https://docs.microsoft.com/zh-tw/windows-hardware/drivers/gettingstarted/writing-a-very-small-kmdf--driver

### 版本庫

https://github.com/HowardWhile/KmdfHelloWorld

### 筆記

```
Driver的程式進入點不是main()，而是DriverEntry。
```



### 遇到錯誤

---

![image-20200505105211711](pic/windows_driver/image-20200505105211711.png)

解法

![image-20200505110438254](pic/windows_driver/image-20200505110438254.png)



---

# [Home](./Home)