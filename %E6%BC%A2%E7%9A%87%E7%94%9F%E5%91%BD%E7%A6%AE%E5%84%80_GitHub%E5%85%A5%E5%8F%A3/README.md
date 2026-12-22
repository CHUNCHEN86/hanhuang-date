# 漢皇生命禮儀｜GitHub Pages 員工入口

## 部署
1. 登入 GitHub 建立新 Repository，例如 hanhuang-date（如使用免費方案可設 Public）。
2. 只上傳 index.html 到 Repository 根目錄並 Commit。
3. Settings → Pages → Source 選 Deploy from a branch。
4. Branch 選 main、資料夾選 /(root)，按 Save。
5. 等待部署完成後，以 Settings → Pages 顯示的網址為準。

參考 GitHub 官方文件：
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 使用
開啟 GitHub Pages 網址，點「進入員工系統」後，在原 Google Apps Script 網頁登入。
這是公開固定入口，不是取代原 APP 的前端。點擊後瀏覽器網址會切換到 Apps Script。
原有 Code.gs、Index.html、試算表、員工密碼均不變。後續若更新原 Apps Script 部署且網址未變，入口不用更新。
若 Apps Script 網址改變，只需調整 GitHub index.html 的 href 後 Commit。

## 注意
本入口不存放密碼、個資、試算表資料或後端程式。公開網站任何人都能看到入口以及 Apps Script 目的網址。
不可將後端程式、員工密碼或案件資料上傳到公開 Repository。應依靠 Apps Script 的後端登入驗證，如可使用公司 Google Workspace，可額外限制存取範圍。
已停用的舊 Apps Script 部署應封存。
