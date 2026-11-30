# 潘陳志孝（ZhiXiao）

你好，我是潘陳志孝，目前正在尋找 **Biz Engineer（商務工程師）** 與 **Backend Engineer（後端工程師）** 相關職位。

我習慣從真實的使用情境出發來設計系統：先把問題背後的需求、流程與限制釐清，再選擇合適的後端架構把服務做出來。過去的專案重心在 **Python / FastAPI 後端開發、資料庫設計、AI / LLM 服務串接與自動化部署**，也有參與 Flutter 前端整合與嵌入式軟硬體開發的經驗。

對我來說，工程工作不只是把功能寫完，更重要的是讓系統在實際環境中穩定運作，並且用清楚的文件和規格，讓工程團隊與業務端都能在同一條線上溝通。

---

## 求職方向與專長

- **Backend Engineer**：熟悉以 FastAPI 開發結構清楚的 RESTful API 與 WebSocket 服務，能處理關聯式資料庫建模（PostgreSQL / SQLAlchemy）、身分驗證（JWT / bcrypt）、LLM 服務串接與降級容錯機制，並搭配 Docker、Nginx 與 GitHub Actions 建立自動化部署流程。
- **Biz Engineer**：開發前會先拆解使用者痛點與商業情境，像是針對台灣長輩防詐需求規劃分級警示與家屬聯防流程，或在語言學習平台中結合 CEFR 分級與地端 LLM 來平衡體驗與 API 成本。能將模糊需求整理成具體的技術規格、API 契約與可展示的原型。

---

## 專案作品

### 1. TrustCircle｜即時全通路防詐偵測與多代理分析系統
> **連結**：[GitHub Repository](https://github.com/zhixiao10/TrustCircle) ｜ [線上展示（Live Demo）](https://trustcircle-gufn.onrender.com/)  
> **技術棧**：`Python` · `FastAPI` · `WebSocket` · `SQLAlchemy 2.0` · `PostgreSQL / SQLite` · `Flutter` · `ONNX` · `pytest` · `Render`

**為什麼做這個專案**  
台灣針對長輩的電信與簡訊詐騙，常利用「地檢署、監管帳戶、偵查不公開」等話術製造緊張感，等事後更新黑名單通常已經太晚。TrustCircle 的目標是在通話或收到簡訊的當下就能即時評估風險，並在風險過高時同步提醒家屬端介入。

**架構與後端實作重點**
- **即時串流與分級流程**：使用 FastAPI 建立 REST API（`/api/v1/*`）與 WebSocket 端點（`/ws/v1/stream-detect`），依風險分數區間（0–29 / 30–59 / 60–100）對應靜默監控、一般提醒、高風險攔截與家屬通知等不同處理層級。
- **雙環境相容的資料庫設計**：以 SQLAlchemy 2.0 規劃 5 張核心資料表（使用者、家屬關係、偵測紀錄、XAI 鑑識報告、詐騙誘捕情報），並透過 `JSON / JSONB` 欄位設定，讓開發階段可直接跑 SQLite、正式環境再無痛切換到 PostgreSQL。
- **LLM 串接與離線降級（Fallback）**：透過 OpenAI-compatible 介面串接 Llama-3-Taiwan-70B 產出四代理可解釋性（XAI）分析報告；考慮到外部推論服務可能逾時或未設定金鑰，另外實作了規則式離線引擎，確保回傳的 JSON 格式一致、核心功能不中斷。
- **測試與技術文件**：撰寫涵蓋風險評分、WebSocket 串流、AI 對話誘捕與 API 契約的 pytest 測試，並補齊 API 參考、資料庫 Schema 與部署手冊，目前也已部署至 Render 提供線上展示。

---

### 2. Lingora（Lingoa）｜AI 多語互動語言學習平台
> **連結**：[GitHub Repository](https://github.com/heliost2002/Lingoa)  
> **技術棧**：`Python` · `FastAPI` · `PostgreSQL` · `SQLAlchemy` · `JWT / bcrypt` · `Ollama (Llama 3)` · `Flutter` · `Docker Compose` · `Nginx` · `GitHub Actions` · `AWS EC2`

**專案背景與產品設計**  
很多語言學習工具停留在背單字或刷選擇題，學習者還是很難真正開口對話。Lingora 把學習流程拆成四個具體的使用情境：自由主題對話、互動故事閱讀、依歐洲語言框架（CEFR A1–C1）編排的結構化課程，以及即時文法與單字分析，並搭配語音輸入朗讀（STT / TTS）與多國語系介面。

**架構與工程重點**
- **模組化後端與驗證機制**：將 FastAPI 後端拆分為 `auth`、`lessons`、`chat` 與 `shared` 共用層，實作 bcrypt 密碼雜湊與 JWT 身分驗證，並以 PostgreSQL 紀錄使用者的語系設定、課程進度與對話歷史。
- **地端 LLM 整合與成本考量**：透過 `httpx` 串接地端執行的 Ollama（Llama 3）處理對話與文法分析，在兼顧回應速度與品質的同時，避免依賴高昂的外部付費 API，也更好掌握資料隱私。
- **容器化與 CI/CD 部署流程**：區分開發與正式環境的 `docker-compose` 設定，並用 GitHub Actions 串起 CI/CD；每次推送與 PR 會自動執行後端檢查與 Flutter 靜態分析，合併至主分支後則自動建置網頁版靜態檔案部署至 Nginx，並透過 SSH 更新 AWS EC2 後端與驗證 `/health`、`/health/db` 健康狀態。

---

### 3. ESP8266 迷你智慧鋼琴｜嵌入式軟硬體整合與網頁互動系統
> **連結**：[GitHub Repository](https://github.com/heliost2002/EmbeddedSystemProject)  
> **技術棧**：`C++` · `ESP8266` · `PlatformIO` · `LittleFS` · `RESTful API` · `HTML / CSS / JavaScript`

**專案收穫**  
這個專案讓我跳出一般雲端伺服器的環境，在記憶體與運算資源都非常有限的微控制器上實作完整的前後端分離系統，也實際體會到輪詢頻率調整、資源配置與低層級錯誤處理對互動流暢度的影響。

**技術實作重點**
- **微控制器端前後端分離**：在 ESP8266 上以 C++（Arduino / PlatformIO）整合 7 鍵實體輸入與軟體音訊合成器（支援 ADSR 包絡與顫音效果），同時架設輕量 HTTP 伺服器，以 RESTful API + JSON 和瀏覽器端介面即時同步狀態。
- **內建檔案系統與多元模式**：透過 `LittleFS` 直接存放並提供前端靜態檔案（支援 `.gz` 壓縮讀取）與使用者的彈奏錄音，完成手動彈奏、錄音回放、三階段教學、聽力測驗、歌曲播放與音符下落節奏遊戲等功能。

---

## 技術能力整理

| 領域 | 常用技術與工具 |
| --- | --- |
| **後端開發** | Python、FastAPI、RESTful API 設計、WebSocket、JWT / bcrypt 驗證、pytest |
| **資料庫** | PostgreSQL（含 JSONB）、SQLAlchemy 2.0、SQLite、Schema 與關聯設計 |
| **AI 應用整合** | LLM 服務串接（Ollama、Hugging Face / OpenAI-compatible）、Fallback 降級設計、ONNX 推論整合 |
| **部署與維運** | Docker / Docker Compose、Nginx、GitHub Actions（CI/CD）、AWS EC2、Render、Git 團隊協作 |
| **前端與跨領域** | Flutter / Dart、HTML / CSS / JavaScript、C++（ESP8266 / PlatformIO） |

---

## 我的工作習慣

1. **先釐清「為什麼做」，再決定「怎麼做」**：動手寫程式前會先把商業目標、使用流程和邊界條件攤開來對齊，避免做到一半才發現方向不對。
2. **為異常情況預留後路**：外部 API 可能逾時、環境可能切換、使用者操作也不會照劇本走，因此在設計系統時會把降級策略、健康檢查與錯誤處理一併考慮進去。
3. **重視文件與可維護性**：習慣在專案中補齊 API 規格、資料庫結構與部署步驟，不論是團隊協作、交接或對外展示都能減少溝通成本。

---

## 聯絡方式

目前正在尋找 **Biz Engineer** 或 **Backend Engineer** 的工作機會。如果你對我的專案有興趣，或想聊聊後端架構與產品開發，歡迎透過以下方式聯繫：

- **GitHub**：[github.com/zhixiao10](https://github.com/zhixiao10)
- **線上作品展示**：[TrustCircle Live Demo](https://trustcircle-gufn.onrender.com/)
