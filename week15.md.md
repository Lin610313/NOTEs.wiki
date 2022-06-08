# How to view and count users on a Linux system
```
1. find files that have been changed 6 days ago but within 14 days.Also the file size should be less than 1M.
When you find those files copy them into/tmp.(One command to do the above mentioned job)

find.-mtime+6-mtime-14-size-1M-exec cp"{}"./tmp\;

2. find the files under /etc  that  contains "localhost".

find /etc-type f-exec grep-wl localhost{}\;

we count the lines of both who and w -h by piping them to wc -l, effectively generating a count of active sessions.
calculate the number of system account

```
![55](https://github.com/Lin610313/NOTEs/blob/main/55.jpg)

![56](https://github.com/Lin610313/NOTEs/blob/main/56.jpg)

![57](https://github.com/Lin610313/NOTEs/blob/main/57.jpg)

![58](https://github.com/Lin610313/NOTEs/blob/main/58.jpg)

```

find  以檔案名稱為主(filename)

grep 檔案內容(content)
```
![59](https://github.com/Lin610313/NOTEs/blob/main/59.jpg)

![60](https://github.com/Lin610313/NOTEs/blob/main/60.jpg)

![61](https://github.com/Lin610313/NOTEs/blob/main/61.jpg)

![62](https://github.com/Lin610313/NOTEs/blob/main/62.jpg)

![63](https://github.com/Lin610313/NOTEs/blob/main/63.jpg)


![64](https://github.com/Lin610313/NOTEs/blob/main/64.jpg)

![65](https://github.com/Lin610313/NOTEs/blob/main/65.jpg)

```
如果要刪除檔案，要看目錄是否擁有w

w:create sub-dirctory,delete files,change names for files or subdirectories.
```
![66](https://github.com/Lin610313/NOTEs/blob/main/66.jpg)

![67](https://github.com/Lin610313/NOTEs/blob/main/67.jpg)


## 用John the Ripper破解密碼
```
破解Linux用戶密碼需要使用到兩個文件（包含用戶的信息和密碼hash值）：

/etc/passwd
/etc/shadow
```
```
創建一個測試用戶-我們就來破解這個用戶密碼

添加一個用戶test，並把密碼設置為password。
```
```
創建新用戶test：

# useradd -m test -G sudo -s /bin/bash
設置test的密碼：

# passwd test

```
```
使用unshadow命令組合/etc/passwd和/etc/shadow

# cd 
# unshadow /etc/passwd /etc/shadow > test_passwd

```
```
用自帶的字典為例，破解命令：

# john --wordlist=/usr/share/john/password.lst test_passwd

```
[https://kknews.cc/code/3vpeby3.html](kknews)

## 在CentOS上安裝 john-the-ripper
```
sudo snap install john-the-ripper
```
