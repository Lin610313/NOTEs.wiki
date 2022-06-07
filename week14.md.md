# grep find差異式備份
```
find是利用檔名和檔案屬性，來找檔案的，grep是對檔案內容逐行掃描，來找匹配的內容

```
![45](https://github.com/Lin610313/NOTEs/blob/main/45.jpg)

## CentOS Linux mount exfat 格式硬碟
```
<html>
<body>
<!--StartFragment--><p style="margin: 0px 0px 1em; padding: 0px; color: rgb(51, 51, 51); font-family: arial; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 1px; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">如果出現以下錯誤訊息</p>

# mount /dev/sdc1 /mnt/usb/ mount: unknown filesystem type 'exfat'
```
如果出現以下錯誤訊息

 # mount /dev/sdc1 /mnt/usb/
 mount: unknown filesystem type 'exfat'
```
```
先檢查是否有以下兩個套件
# rpm -qa | grep exfat
fuse-exfat-1.2.7-1.el7.nux.x86_64
exfat-utils-1.2.7-1.el7.nux.x86_64
```
```
如果沒有的話，依照以下步驟安裝
# yum -y install epel-release
release-0-5.el7.nux.noarch.rpm
# yum -y install fuse-exfat exfat-utils
# mount /dev/sdc1 /mnt/usb/
FUSE exfat 1.2.7

# df -h
/dev/sdc1                466G   18M  466G   1% /mnt/usb
```
[CentOS Linux mount exfat 格式硬碟](https://helloworld.pixnet.net/blog/post/47458574-centos-linux-mount-exfat-%e6%a0%bc%e5%bc%8f%e7%a1%ac%e7%a2%9f)


![46](https://github.com/Lin610313/NOTEs/blob/main/46.jpg)

![47](https://github.com/Lin610313/NOTEs/blob/main/47.jpg)

```
yum install epel-release-y

yum install ntfs-3g-y
```
## mount - 掛載儲存裝置指令

```
有某分個區空間不足時，可透過 mount 來自由擴充，就算是不同顆硬碟也行
mount-t vfat/dev/sdb/media
```
![48](https://github.com/Lin610313/NOTEs/blob/main/48.jpg)

![49](https://github.com/Lin610313/NOTEs/blob/main/49.jpg)

![50](https://github.com/Lin610313/NOTEs/blob/main/50.jpg)

```
One our user can belong to many groups.
wheel (this user can change to super user)
```
![51](https://github.com/Lin610313/NOTEs/blob/main/51.jpg)

![52](https://github.com/Lin610313/NOTEs/blob/main/52.jpg)

![54](https://github.com/Lin610313/NOTEs/blob/main/54.jpg)


```
in centos system, uid < 1000 (system account), >=1000 (normal user account)

system account (nologin)  , user account (bash)
```

![53](https://github.com/Lin610313/NOTEs/blob/main/53.jpg)

```
DevOps (Development + Operations)

運維工程師
```


