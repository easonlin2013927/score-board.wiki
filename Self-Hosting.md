# 自行部署

[返回首頁](https://github.com/easonlin2013927/score-board/wiki/Home) · [直接使用官方部署](https://score-board-4gz.pages.dev/)

一般使用者可直接使用上方網站連結。若要使用自己的網址、控制部署帳戶或修改程式，則可以自行部署。這是純靜態 HTML、CSS、JavaScript 專案，沒有套件安裝或編譯步驟。

## 用 Cloudflare Pages 部署

1. 將 [score-board 儲存庫](https://github.com/easonlin2013927/score-board) Fork 到自己的 GitHub 帳戶。
2. 到 Cloudflare Dashboard 的 **Workers & Pages**，建立 Pages 專案並選擇 **Connect to Git**，連接剛才的儲存庫。
3. 選擇 `main` 作為正式分支；Framework preset 選 **None**。此專案不需建置，Build command 留空。Build output directory 指向儲存庫根目錄（介面要求值時填 `/`；若 `/` 已由介面顯示為前綴，則留空）。Root directory 與環境變數留空。
4. 完成部署後，先開啟 Cloudflare 提供的 `*.pages.dev` 網址確認網站。之後推送到連接的 `main` 分支，Cloudflare Pages 會自動重新部署。

部署設定與 Git 連線選項可能隨 Cloudflare 介面更新；請對照 [Pages Git 連線指南](https://developers.cloudflare.com/pages/get-started/git-integration/)與[建置設定](https://developers.cloudflare.com/pages/configuration/build-configuration/)。

## 加入自訂網域

在 Pages 專案開啟 **Custom domains → Set up a domain**，先將網域關聯到 Pages 專案，再依畫面處理 DNS。根網域通常需要使用 Cloudflare 的 nameserver；子網域可使用指向 Pages 網址的 CNAME。不要只新增 DNS 記錄而跳過 Pages 專案內的關聯步驟。細節見 [Cloudflare 自訂網域文件](https://developers.cloudflare.com/pages/configuration/custom-domains/)。

## 自行部署後的資料

原本站點的分數不會自動出現在新網域。請先在舊站逐一匯出 JSON，再到新站匯入；不同網域各有獨立的瀏覽器儲存空間。[查看資料移轉步驟](https://github.com/easonlin2013927/score-board/wiki/Data-and-Backup)。
