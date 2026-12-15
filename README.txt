OMR Studio V5.0 測試版

1. 先備份舊版 JSON 或匯出完整 Excel。不要刪除原 GAS 資料庫。
2. 將 index.html、AI.html 放在同一 GitHub Pages 目錄。不要上傳學生 Excel 或照片至 GitHub。iPad Safari 直接開啟 HTTPS 網址，不要嵌入 Google Sites。電腦可嘗試本機 HTML，但相機與 OAuth 不保證可用；本版依賴 CDN，非完整離線 PWA。
3. 在網頁下載 Excel 範本，或使用舊版匯出的完整 Excel。上傳原始 .xlsx 至私人 Google Drive，不要轉換為 Google 試算表。從 Drive 檔案網址 /d/ 與 /view 間取得檔案 ID。
4. Google Cloud Console (https://console.cloud.google.com/) 建立專案，啟用 Google Drive API。Google Auth Platform 設定品牌、受眾（個人帳號選 External，測試模式加入自己的 Google 帳號），建立 Web application OAuth Client。Authorized JavaScript origins 填 https://suyansyue.github.io （不含路徑）。不需 client secret，不需 redirect URI。學校帳號可能受管理員限制。
5. 本版使用完整 Drive scope，因為需要讀寫使用者自行上傳的既有 Excel；授權範圍較大，僅供本人私人測試，勿公開提供他人授權。未來應改用 Picker + drive.file 最小權限。若不願授權，使用手動 Excel 匯入匯出即可。
6. 網頁按設定連線，填 Client ID 及 Excel ID，按 Google 登入，讀取雲端 Excel，確認合併。閱卷後按儲存至雲端。另一裝置先讀取再工作。權杖僅存記憶體，過期重新登入。不要同時寫入；版本檢查並非原子鎖。衝突先備份本機 JSON，人工比對後再合併，勿直接拉取覆蓋未同步資料。
7. AI.html 同一來源可共用連線設定，但須各自登入；讀取雲端 Excel，分析仍為手動 AI 提示詞流程，圖譜本機保存。AI 不寫回雲端。
8. 相機測試：先用假名單、40 題測驗，答案卡頁列印 A4 雙卡，裁切後掃描。啟動相機會開始連續辨識，每張成功後仍須確認。實體辨識閾值、iPad Safari、OAuth 與 Drive 寫入尚未實測。照片不包含於雲端 Excel，請另備份 JSON。每次同步重建整份 Excel，不保留任意自訂分頁與格式。
