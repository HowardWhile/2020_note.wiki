# Remote Debug

[TOC]

## 在 Visual Studio 中對 c # 或 Visual Basic 專案進行遠端偵錯

https://docs.microsoft.com/zh-tw/visualstudio/debugger/remote-debugging-csharp?view=vs-2019

先按這這個頁面提配置好兩台電腦就可以進行遠端debug

---

遠端

安裝工具 VS_RemoteTools.exe

https://visualstudio.microsoft.com/zh-hant/downloads/

![image-20200926164501269](pic/RemoteDebug/image-20200926164501269.png)



![image-20200926170835644](pic/RemoteDebug/image-20200926170835644.png)

![image-20200926171123916](pic/RemoteDebug/image-20200926171123916.png)



記得要開

![image-20200926171158252](pic/RemoteDebug/image-20200926171158252.png)

---

本地端

![image-20200926171341038](pic/RemoteDebug/image-20200926171341038.png)



![image-20200926171439347](pic/RemoteDebug/image-20200926171439347.png)

---

成功

![image-20200926163710186](pic/RemoteDebug/image-20200926163710186.png)



## 自動更新程式到遠端的方法

### 方法一

新增一個組態DebugRemote，複制上方筆記中提到的Debug組態

![image-20200926164219784](pic/RemoteDebug/image-20200926164219784.png)

直接輸出到本地的絕對路徑 例如`C:\HOW\DebugRemote\remote_debug\`，這個路徑與遠端的路徑一致。

![image-20200926171630504](pic/RemoteDebug/image-20200926171630504.png)

編寫建制後事件

https://unix.stackexchange.com/questions/374823/how-to-copy-directories-via-ssh

https://alvinalexander.com/linux-unix/how-use-scp-without-password-backups-copy/

https://stackoverflow.com/questions/23080097/command-to-automatically-input-password-for-pscp

![image-20200928103326406](pic/RemoteDebug/image-20200928103326406.png)

```powershell
pscp -pw ipch -r $(OutDir) ipcha@192.168.43.191:$(OutDir)
```

```powershell
# test
#pscp -pw password -r $(OutDir) User@IP:$(OutDir)
#pscp -pw ipch -r C:\HOW\DebugRemote\remote_debug ipcha@192.168.43.191:C:\HOW\DebugRemote\remote_debug
```

#### 在Windows上安裝SSH server

為了要讓pscp指令可以使用

遠端必須安裝SSH Server，本地端使用

https://www.mcclellandlegge.com/2017-02-24-installsshd/

---

### 方法二(這個方法比較簡單)

使用資料夾共用的方法，在遠端電腦上開啟一個共享資料夾如下圖

![image-20201020163838189](pic/RemoteDebug/image-20201020163838189.png)

在本地與遠端都確認可以連接得到`\\IPCHA-PC\Share`

![image-20201020164028590](pic/RemoteDebug/image-20201020164028590.png)

維護建置輸出路徑到對應位置

![image-20201020164113591](pic/RemoteDebug/image-20201020164113591.png)





# [Home](./Home)