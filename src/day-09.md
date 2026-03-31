# [Day9] 網路與自訂網頁 — 30 天入門 Cloudflare


![Day 09 圖 1](./images/day-09/image-01.png)

在 Cloudflare 中有許多網路設定可以決定是否開啟，也可以自定義錯誤頁面的資訊，本篇來簡單說明一下。

### 網路

在網路設定中我們可以開啟如 HTTP/2、HTTP/3、WebSocket、gRPC 等設定，比較常遇到的問題是，免費版只允許最大上傳檔案大小為 100MB，企業方案最大可以到 500MB。

![Day 09 圖 2](./images/day-09/image-02.png)

![Day 09 圖 3](./images/day-09/image-03.png)

### 自訂網頁

自訂網頁可以個人化 Cloudflare 向訪客呈現的錯誤和查問頁，避免顯示一些錯誤訊息出來，但需要升級到 Pro 以上才能使用，可以個人化的選項如下：

![Day 09 圖 4](./images/day-09/image-04.png)

![Day 09 圖 5](./images/day-09/image-05.png)

### 結語

基本上 Cloudflare 網路支援我們各種使用情境，使用自訂網頁也能統一管理錯誤訊息呈現的頁面。

**▶ 閱讀更多本系列文：**[**30 天入門 Cloudflare**](https://medium.com/chouhsiang/cloudflare-30-days/home)

**▶ 下一篇：**[**[Day10] WAF — 30 天入門 Cloudflare**](https://medium.com/chouhsiang/30%E5%A4%A9%E6%90%9E%E6%87%82cloudflare-10-waf-a917272cbb55)