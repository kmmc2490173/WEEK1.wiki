介紹需要使用Github、gitlab 以及上課使用的FB

網頁:前端、後端

前端:1.HTML(2week)、CSS(1 week)、JavaScript(*)(1上)

後端:deno+框架oar(PHP、ASP、Ruby Rail、GO)

架站:網頁github page、網站linode(5 美金)(自建)

HTML+CSS+JavaScript = HTML+CSS+JavaScript+DOM+BOM+Camvas+Storage

C:系統程式、計算機結構

python:軟體工程與演算法、AI

***
*wiki*

#->第一層標題

、、、html 、、、->顯示html原始碼

## 一级標題

## 二级標題

段落以空白行分隔。

行末兩個空格  産生斷行。

文本屬性：_斜體_、
**粗體**、`等寬字型Monospace`。

水平線：
--

列表：

  * 張三
  * 李四
  * 王二

編號列表：

  1. 不論
  2. 三七
  3. 二十一



> Markdown使用電郵用字元「>」來引用。

行間<abbr title="Hypertext Markup Language">HTML</abbr>亦受支援。

## VScode terminal

cd 資料夾路徑名稱/ : 切換到那個資料夾 
pwd : 查看目前資料夾路徑
ls –A : 顯示隱藏檔

git是版本管理軟體
git clone + 連結: 可以把網站的儲存庫資料丟到VS裡面(存在目前資料夾路徑) 


資料上傳3步驟
git add –A : 把所有資料加進儲存庫
git commit –m ”content” : 加一個訊息到儲存庫顯示頁面
git push origin main : 把所有專案推到網站上 (可能要輸入那個網站的帳密)


4部重置硬體分支

第一步：git checkout <branch_name>
很明顯，進入那個分支。
第二步 ：git pull -s recursive -X theirs
進行遠程分支更改，並在發生衝突時將其替換。在這裡，如果您這樣做，git status您將得到類似這樣的信息，那麼您的分支將在“提交/主”之前3次提交。
第三步 ：git reset --hard origin/<branch_name>
第四步 ：git fetch
硬重置您的分支。



