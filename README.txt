# 電子名片管理系統 v2（Google Drive 雲端版）

## 已實作
- IndexedDB 本機資料庫、名片新增／編輯／刪除／搜尋
- 正反面圖片上傳（縮圖壓縮後以資料 URI 保存）
- 瀏覽器端 Tesseract.js OCR（繁體中文＋英文）
- Google OAuth 授權，使用 `drive.appdata` scope
- 將名片資料同步到 Google Drive `appDataFolder`
- 離線時本機暫存；恢復連線後可自動同步
- JSON 完整備份／匯入、CSV 匯出
- PWA manifest 與 Service Worker 基礎快取

## 上線前必要設定
1. 將本資料夾部署到 HTTPS 靜態網站（例如你自己的網域或支援 HTTPS 的靜態網站服務）。
2. 在 Google Cloud Console 建立專案並啟用 Google Drive API。
3. 設定 OAuth consent screen，建立 OAuth 2.0 Client ID，類型選 Web application。
4. 在 Authorized JavaScript origins 加入網站的 HTTPS origin（例如 `https://cards.example.com`）。
5. 開啟網站，在「首次設定」貼上 Client ID，儲存並重新整理，再連結 Google Drive。
6. 若 OAuth app 處於 Testing，將你的 Google 帳號加入 Test users。

## 重要限制／目前版本定位
- Google `appDataFolder` 是應用程式專屬的隱藏資料夾，通常不會出現在 Google Drive 一般檔案列表。使用者透過本系統或 JSON 匯出管理資料。
- 這是可試用的 MVP。首次跨裝置登入時會讀取雲端資料；本機有待同步變更且偵測到雲端版本更新時，會提示採用本機或雲端版本。多人同時編輯、細緻欄位級合併及刪除墓碑的進階衝突處理尚未完成。
- 目前把名片圖片壓縮後嵌入單一 JSON 雲端檔案，適合個人中小型名片庫；大量高解析圖片時建議改成「每張圖片獨立 Drive 檔案＋索引資料檔」。
- OCR 引擎與語言資料第一次使用需要網路；OCR 本身在瀏覽器端執行。
- IndexedDB 是每個瀏覽器／裝置各自一份。清除瀏覽器網站資料可能刪除本機快取；請定期匯出 JSON。
- OAuth token 只保留在頁面記憶體，不寫入 localStorage；重新開啟頁面可能需要重新授權。
- 單純把檔案以 `file://` 開啟無法使用可靠的 PWA／OAuth 流程，請部署到 HTTPS。
