Butter Day 奶油日常｜GitHub Pages 發布版

【快速發布】
1. 解壓縮本 ZIP。
2. 登入 https://github.com/ ，按 New 建立 Repository（可設 Public）。
3. Repository 名稱可用 butter-day。
4. 將本資料夾內的「所有檔案與 images 資料夾」上傳到 Repository 根目錄。
   注意：index.html 必須直接位於 Repository 根目錄，不要再多包一層 butter_day_website 資料夾。
5. 進入 Repository 的 Settings → Pages。
6. 在 Build and deployment 的 Source 選 Deploy from a branch。
7. Branch 選 main，資料夾選 /(root)，按 Save。
8. 等待 GitHub Pages 部署完成，回到 Settings → Pages 取得公開網址。

【網站功能與限制】
- 本網站使用 HTML、CSS、原生 JavaScript，無需 npm、建置指令或伺服器。
- 所有商品圖片都放在 images 資料夾，網頁使用相對路徑，支援 GitHub Pages 專案網址。
- 購物車、收藏、商品管理、瀏覽次數與聯絡表單展示資料使用瀏覽器 localStorage。
- localStorage 只保存在目前瀏覽器／裝置，不會跨裝置同步；清除網站資料會重置。
- 聯絡表單只會在瀏覽器暫存展示資料，不會寄出 Email。
- 購物車為展示用途，沒有真實結帳、金流、會員或雲端訂單。
- 管理後台沒有登入驗證，不應放入真實營運資料或公開敏感資訊。

【本機預覽】
Windows 可雙擊「Open Website.bat」，或直接開啟 index.html。

【若更新網站】
修改檔案後重新上傳／Commit 到 main 分支，GitHub Pages 會自動重新部署。
