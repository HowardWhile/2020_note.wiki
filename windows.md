# Windows

[TOC]

## Windows Embedded Standard 7 

https://unpstudio.pixnet.net/blog/post/372715343-%E8%BB%9F%E9%AB%94%E5%88%86%E4%BA%AB%EF%BC%9Awindows-embedded-7-with-sp1-install

https://blog.xuite.net/trad546/blog/62913637

嵌入式的windows7有許多坑

我選擇安裝Application Compatibility這個模板

### 公司用版權貼紙但是序號怎麼更新上去

https://www.sevenforums.com/windows-updates-activation/120830-windows-embedded-standard-7-product-activation.html

https://keygenninja.com/serial/windows_embedded_standard_7.html

Windows Embedded Standard 7 沒有更新序號的程式 slui.exe 所以既使有序號也輸入不進去

直接打指令更新序號

```powershell
# slmgr.vbs /ipk XGY72-BRBBT-FF8MH-2GG8H-W7KCW
slmgr.vbs /ipk <key>
```



### .NET Framework 4.8的安裝

#### 安裝Runtime

https://dotnet.microsoft.com/download/dotnet-framework/net48

會遇到憑證的問題必須先匯入憑證



#### 憑證問題

https://zys-notes.blogspot.com/2020/07/net-framework.html

---

### Clonezilla備份時會失敗

錯誤訊息`This disk contains mismatched GPT and MBR partition.....`

http://benkong318it.blogspot.com/2016/05/windows-7-clonezilla.html



```bash
sudo gdisk /dev/sda

GPT fdisk (gdisk) version 0.7.2
Partition table scan:
MBR: MBR only
BSD: not present
APM: not present
GPT: present
Found valid MBR and GPT. Which do you want to use?
1 - MBR
2 - GPT
3 - Create blank GPT

回應系統 (Your answer): 1
Command (? for help): x

Expert command (? for help): z
About to wipe out GPT on /dev/sda. Proceed? (Y/N): y
GPT data structures destroyed! You may now partition the disk using fdisk or
other utilities.
Blank out MBR? (Y/N): n <--- *** 一定要答"NO"(n), 千萬別回答了(Y)!
```



# [Home](./Home)

