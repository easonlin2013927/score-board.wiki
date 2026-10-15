# 自行部署

[返回首頁](https://github.com/easonlin2013927/score-board/wiki/Home) · [直接使用官方部署](https://easonlin2013927.github.io/score-board/)

一般使用者可直接使用上方網站連結。若要使用自己的網址、控制部署帳戶或修改程式，則可以自行部署。這是純靜態 HTML、CSS、JavaScript 專案，沒有套件安裝或編譯步驟。

## 用 GitHub Pages 部署

1. 將 [score-board 儲存庫](https://github.com/easonlin2013927/score-board) Fork 到自己的 GitHub 帳戶。
2. 在 Fork 的儲存庫開啟 **Settings → Pages → Build and deployment**。
3. 將 Source 設為 **Deploy from a branch**，選擇 `main` 分支及 `/(root)` 資料夾，按 **Save**。此專案不需建置指令。
4. 等待首次部署完成，再開啟 GitHub Pages 提供的網址。之後推送到 `main` 時，網站會自動更新。

設定方式請參考 [GitHub Pages 發布來源文件](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

## 加入自訂網域

在儲存庫的 **Settings → Pages → Custom domain** 輸入網域，再依畫面與 DNS 供應商設定記錄。子網域通常使用指向 `<帳號>.github.io` 的 CNAME；根網域需使用 GitHub 文件指定的記錄。設定前請參考 [GitHub Pages 自訂網域文件](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)。

## 自行部署後的資料

原本站點的分數不會自動出現在新網域。請先在舊站逐一匯出 JSON，再到新站匯入；不同網域各有獨立的瀏覽器儲存空間。[查看資料移轉步驟](https://github.com/easonlin2013927/score-board/wiki/Data-and-Backup)。
