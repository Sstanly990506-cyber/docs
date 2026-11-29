讀書助手 V1（獨立網頁版，不是 LockIn 的 fork）
部署：將 index.html、manifest.webmanifest、sw.js、icon.png、icon512.png 放入同一個網站根目錄。可用 GitHub Pages 等 HTTPS 靜態網站。若用 GitHub Pages，建立新公開儲存庫、上傳檔案（不要只上傳 ZIP）、Settings → Pages → Deploy from a branch → main / root。
iPhone：Safari 開啟 HTTPS 網址 → 分享 → 加入主畫面。鏡頭功能需使用者主動開啟、允許權限及網路下載 AI 模型。不要用 file:// 或 HTTP 測試鏡頭。
功能：學習／休息計時、暫停與結束、本機歷史及 CSV、選用臉部有無偵測及溫和提醒。無付費 API、無影像上傳功能、不辨識身分。並不能知道是否專心，也不能辨識滑手機。第三方模型與程式庫從 CDN 載入。實機 iOS 尚未測試。
