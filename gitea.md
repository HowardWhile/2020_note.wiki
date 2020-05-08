# gitea

[TOC]

## 官方網站

https://gitea.io/zh-tw/

## 安裝細節

### 下載最新版的安裝檔

目前最新版是1.11.4

https://github.com/go-gitea/gitea/releases/download/v1.11.4/gitea-1.11.4-windows-4.0-amd64.exe

![image-20200508090725518](pic/gitea/image-20200508090725518.png)

其他版本

https://dl.gitea.io/gitea/

https://github.com/go-gitea/gitea/releases

---

### 執行.exe

執行.exe後打開瀏覽器連上127.0.0.1:3000

註冊第一個使用者會需要設定初始設定

![image-20200508113505337](pic/gitea/image-20200508113505337.png)

這邊使用SQLite當作資料庫，gitea.db不會自行產生必須要使用DB Browser建立一個新的

![image-20200508113809396](pic/gitea/image-20200508113809396.png)

![image-20200508113847729](pic/gitea/image-20200508113847729.png)

---

### 編輯app.ini



---

### 開機就執行server

https://docs.gitea.io/zh-tw/windows-service/

```powershell
sc create gitea start= auto binPath= "\"D:\gitea\gitea.exe\" web --config \"D:\gitea\custom\conf\app.ini\""
```



---

# [Home](./Home)