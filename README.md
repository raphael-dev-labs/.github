# 🚀 Raphael's Dev Labs

歡迎來到我的個人開發實驗室！這裡記錄了我所有的 Side Projects、自動化工具與技術實驗。

## 🗺️ 專案藍圖 (Project Roadmap)

| 專案名稱 | 領域分類 | 目前狀態 | 技術棧 (Tech Stack) | 簡介 |
| :--- | :--- | :--- | :--- | :--- |
| **stock-analysis-core** | 金融科技 | 🚧 開發中 | Python, Pandas | 📈 台灣/美股數據爬取與技術指標分析核心 |
| **infra-shared-services**| 基礎建設 | 🚧 開發中 | Python, LINE API | 🔔 統一的 LINE/Telegram 通知與公用工具 |
| *Smart Home Bot* | 自動化工具 | 💡 想法中 | Node.js, MQTT | 🏠 串接智慧家電的 LINE 機器人 (未來專案) |
| *AI Resume Scraper* | 人工智慧 | 💡 想法中 | Python, OpenAI | 🤖 自動篩選與分析履歷工具 (未來專案) |

## 🛠️ 開發規範 (Global Standards)
1. **密鑰管理**：所有 API Keys、Token 與密碼絕不上傳 GitHub，本地一律使用 `.env` 檔案管理。
2. **通知機制**：所有專案的通知需求，一律呼叫 `infra-shared-services` 模組，不重複造輪子。
