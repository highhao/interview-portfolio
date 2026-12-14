# 技術作品集

以後端系統設計、外部 API 整合與資料處理自動化為主，整理專案流程、個人職責與架構設計。

## 專案案例

- **[Lingua Bridge｜中英雙向語音翻譯](#lingua-bridge)**：在 Google Meet 中切換原聲與譯音，整合 Gemini Live API、WebSocket 與虛擬麥克風。
- **[產險投保平台｜車險與旅平險](https://github.com/highhao/insurance-saas-platform)**：多家保險公司 API 整合、投保流程與服務分工。
- **[多使用者遊戲操作平台](https://github.com/highhao/desktop-control-platform)**：多使用者授權、Web UI 與本機 Agent／Worker 協作。
- **[試算表專案追蹤同步](https://github.com/highhao/google-sheets-sync)**：多人資料同步與欄位衝突處理。
- **[酒類商品資料擷取](https://github.com/highhao/alcohol-product-scraper)**：靜態／動態來源擷取與商品欄位統一。
- **[Flask 電商網站](https://github.com/highhao/flask-ecommerce)**：商品、購物車、訂單與付款整合。
- **[Java 計算機](https://github.com/highhao/java-calculator-demo)**：四則運算、精度處理與 Undo／Redo。
- **[電商轉盤抽獎](https://github.com/highhao/java-lottery-demo)**：共享庫存、會員抽獎與資料庫交易一致性。

## Lingua Bridge

在 Google Meet 和海外朋友約時間時，我希望能直接用中文回答，讓對方聽到英文，也能把對方的英文轉成中文語音與字幕。這個 Windows 一對一通話原型只需一方設定，朋友沿用原本的 Meet 即可。

- **產品設計**：分開控制自己聽到的聲音與送給對方的聲音。切換原文和繁中字幕不影響通話音訊。
- **後端分工**：Spring Boot 負責本機存取驗證與翻譯方向查詢。Python FastAPI 透過 WebSocket 處理兩條獨立的語音串流，串接 Gemini Live API。Vue 3 負責裝置選擇、字幕與播放。
- **驗證與限制**：以自動化測試檢查重複連線、異常音訊、逾時與資源釋放。長句延遲、回音及遠端聽感仍需實機驗證。

原始碼採私人儲存庫管理，可依需要提供審查權限。
