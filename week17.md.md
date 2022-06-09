#   "#" 
```
# (代表註解)
```

##  ";"
```
....;....(不管" ; "前面是否錯誤，後面都會執行完畢)

```
![68](https://github.com/Lin610313/NOTEs/blob/main/68.jpg)

##  "&&"
```
... && ...(前面未通過，後面就不會執行了)
```
![69](https://github.com/Lin610313/NOTEs/blob/main/69.jpg)

```
... && ... || ... (第一個通過，執行第二個)(第一個未通過，跳到第三個執行)

```
![70](https://github.com/Lin610313/NOTEs/blob/main/70.jpg)

### echo
```
echo is a shell builtin(echo是內置指令)
echo可以是內置指令，也可以是外部命令
內置指令會優先執行
```

```
#?   show the result for the previous command. 0: success others:fail
```
### $$    $?   $#   $@   $_   !!
```
$$  獲取當前shell的PID
$?  上一個命令的退出状态
$#  執行命令行(腳本)參數的總個数
$@   這個執行程序的所有參數
$_  在此之前執行的命令或者腳本的最后一个參數


```

![71](https://github.com/Lin610313/NOTEs/blob/main/71.jpg)

```
zombie process ; orphan process

```

![72](https://github.com/Lin610313/NOTEs/blob/main/72.jpg)

## Zombie 程式
```
某行程已結束，但其父行程(parent process)並未取得該行程之結束狀態，則該行程就會變成zombie process，直到其父行程呼叫wait()取得該行程結束狀態
```
![73](https://github.com/Lin610313/NOTEs/blob/main/73.jpg)


![74](https://github.com/Lin610313/NOTEs/blob/main/74.jpg)


## " su "   v.s  " su - "
```
su只是切換了root身份，但Shell環境仍然是普通用戶的Shell
而su-連用戶和Shell環境一起切換成root身份了
```

![75](https://github.com/Lin610313/NOTEs/blob/main/75.jpg)
```
set可以用來顯示系統的環境變亮還有自己定義的變量
```
```
env: display system enviromental variables
```


## 區域簡介
```
firewalld 的區域（zone）可用來設定網路連線、介面等所處的運作環境，對內使用的區域其防火牆規則會較為寬鬆，反之若是對外的區域其規則會較為嚴謹。

一條網路連線或介面只能隸屬於一個區域，我們可以自訂區域的設定，也可以直接從 firewalld 預設的幾個區域中選擇
```
```
<html>
<body>
<!--StartFragment-->

區域 | 描述
-- | --
drop | 任何往內的封包都會被丟棄，只允許往外傳送的封包。
block | 任何來自於外部的連線都會被阻擋，只允許自己系統主動建立的連線。
public | 公開區域，預設不信任其他電腦與網路，只有被允許的連線才能進入。通常大部分的連線設定都會放在這裡。
external | 公開區域，適用於 NAT 網路環境。
dmz | 非軍事區域（demilitarized zone，有點像是放在外頭的危險區域），允許外部的連線進入，但其對內的連線則有限制，只有被允許的連線才能連進內部網路。
work | 公司內部等工作區域，在此區域中不應該會有惡意的攻擊者。只有被允許的連線可以進入。
home | 家裡頭的網路區域，在此區域中不應該會有惡意的攻擊者。只有被允許的連線可以進入。
internal | 內部網路區域，在此區域中不應該會有惡意的攻擊者。只有被允許的連線可以進入。
trusted | 完全信任的區域，接受所有連線。

<!--EndFragment-->
</body>
</html>
```


```
reload  is not equal to restart

if you can use "reload", use "reload" first

restart = stop + start
```



