# 通配符
```
通配符(wildcard):是用來匹配檔案名稱的  正則表達室友來表達檔案內容的 (regular expression)
```
## 通配符规则：
```
 *   代表任意字符(0到多个)
？  代表一个字符
!  在方括號中排除字符
[ ]  中间为字符组合，仅匹配其中任一一个字符
-   匹配一個範圍內的字符。記住以升序指定字符（A 到Z，而不是Z 到A）
#   匹配任意單個數字字符
```

## grep
```
可以從串流資料或檔案中，使用關鍵字或正規表示法（regular expression）篩選出想要尋找的資料，並且顯示出來
grep 這個指令名稱其實是來自於正規表示法的 g/RE/p，其意義是代表以正規表示法全域搜尋並列印出來（globally search for RE and print it）
```
### grep 語法
```
grep 關鍵字 檔案1 檔案2 ...
cat httpd.conf | grep -v "^$" | grep -v "^#"
```
```
w: write  q:quit   wq:write and quit   q!:quit and give up modified things
```
![42](https://github.com/Lin610313/NOTEs/blob/main/42.jpg)
![43](https://github.com/Lin610313/NOTEs/blob/main/43.png)



![44](https://github.com/Lin610313/NOTEs/blob/main/44.jpg)
