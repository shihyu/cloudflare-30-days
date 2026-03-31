# [Day29] Zero Trust Log — 30 天入門 Cloudflare


![Day 29 圖 1](./images/day-29/image-01.png)

本篇會說明如何查看 Cloudflare Access、Gateway 的 Log 紀錄。

### Admin Log

在 Zero Trust 後台選擇「Logs」的「Admin」，可以查看設定檔的變更紀錄。

![Day 29 圖 2](./images/day-29/image-02.png)

### Access Log

在 Zero Trust 後台選擇「Logs」的「Access」，可以查看 Access 驗證的紀錄，通過或不通過都會顯示。

![Day 29 圖 3](./images/day-29/image-03.png)

### Gateway Log

在 Zero Trust 後台選擇「Logs」的「Gateway」，可以查看 DNS、Network、HTTP 等裝置紀錄。

![Day 29 圖 4](./images/day-29/image-04.png)

### 分析

在 Analytics 還可以分析，哪些網址使用者最常造訪，並幫忙統計起來。

![Day 29 圖 5](./images/day-29/image-05.png)

![Day 29 圖 6](./images/day-29/image-06.png)

### 結語

透過以上 Log 紀錄，Gateway 可以監控並管理使用者的上網行為，Access 可以要求使用者造訪網站時候進行身份驗證。

**▶ 閱讀更多本系列文：**[**30 天入門 Cloudflare**](https://medium.com/chouhsiang/cloudflare-30-days/home)

**▶ 下一篇：**[**[Day30] 安全防護 — 30 天入門 Cloudflare**](https://medium.com/chouhsiang/30%E5%A4%A9%E6%90%9E%E6%87%82cloudflare-30-abc%E5%AE%89%E5%85%A8%E9%98%B2%E8%AD%B7-20d65ed6d154)