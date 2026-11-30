# 潘陳志孝（ZhiXiao）

**Biz Engineer（商務工程師）｜Backend Engineer（後端工程師）｜AI & 測試自動化**

**繁體中文** · [English](README.en.md)

國立臺中科技大學資訊工程系大四應屆畢業生，專注於 **Python / FastAPI 後端系統開發、關聯式資料庫設計、AI / LLM 服務整合、自動化測試（pytest）與雲端 CI/CD 部署**，同時具備將商業需求轉化為技術架構與線上產品原型的實務經驗。

[職能定位](#職能定位) · [專案作品](#專案作品) · [技術棧](#技術棧) · [學歷與獲獎](#學歷與獲獎) · [聯絡方式](#聯絡方式)

---

## 關於我

你好，我是潘陳志孝，目前正在尋求 **Biz Engineer** 或 **Backend Engineer** 相關職位。

在專案開發過程中，我習慣先釐清業務情境、使用流程與系統限制，再著手規劃資料模型、API 規格與部署架構。過去的開發經驗涵蓋即時串流後端、地端大型語言模型（LLM）整合、容器化 CI/CD 部署，以及資源受限環境下的嵌入式 HTTP 服務設計。我重視系統在真實環境中的穩定度、容錯能力與維運成本，也習慣透過清晰的技術文件降低工程與跨部門協作的溝通門檻。

---

## 職能定位

| 目標職位 | 核心能力與專案實務 |
| --- | --- |
| **Backend Engineer** | 熟悉 Python / FastAPI 模組化架構、RESTful API 與 WebSocket 即時串流開發、PostgreSQL（JSONB）/ SQLAlchemy 2.0 資料庫設計、JWT / bcrypt 身分驗證、LLM 非同步整合與降級容錯機制，並具備 Docker Compose、Nginx、AWS EC2 / ALB 與 GitHub Actions CI/CD 實作經驗。 |
| **Biz Engineer** | 具備從使用者痛點與商業成本切入系統設計的能力，例如在防詐系統中設計風險分級與家屬聯防機制、在語言學習平台評估商用 API 費用與隱私而導入地端 Ollama 推論。擅長將需求收斂為可執行的 API 契約、資料庫 Schema、維運手冊與可互動展示的線上版本。 |

---

## 專案作品

### 1. TrustCircle｜即時全通路防詐偵測與多代理鑑識平台

| 專案資訊 | 內容 |
| --- | --- |
| **Repository** | [github.com/zhixiao10/TrustCircle](https://github.com/zhixiao10/TrustCircle) |
| **Live Demo** | [trustcircle-gufn.onrender.com](https://trustcircle-gufn.onrender.com/) |
| **核心技術** | `Python` `FastAPI` `WebSocket` `SQLAlchemy 2.0` `PostgreSQL (JSONB)` `SQLite` `Llama-3-Taiwan-70B` `Flutter` `ONNX` `pytest` `Render` |

#### 專案背景與產品設計考量
台灣針對高齡族群的電信與簡訊詐騙，多半透過「地檢署、檢察官、監管帳戶、偵查不公開」等話術在短時間內製造心理壓力；傳統事後更新黑名單的方式往往無法在通話當下即時阻斷風險。

在規劃 TrustCircle 時，系統重點放在三個實際需求：其一，通話與簡訊輸入必須具備毫秒級的即時風險回饋，不能因等待雲端 LLM 推論而延遲介面警示；其二，風險判定需要提供可解釋的依據，讓使用者與家屬能理解可疑之處；其三，在未配置外部推論金鑰或雲端服務異常時，核心功能仍須維持完整運作。

#### 系統資料流
```text
Flutter App (語音逐字稿 / 簡訊 / 網址)
   ├── WebSocket (/ws/v1/stream-detect) ──► 即時規則引擎評分 ──► FAST_PATH_SIGNAL
   │                                       └── 非同步節流排程 ──► Llama-3-Taiwan-70B / 規則式 Fallback ──► XAI_REPORT
   └── REST API (/api/v1/*) ──────────────► 會話紀錄 / 24h 統計 / 家屬聯防 / AI 誘捕對話 ──► PostgreSQL / SQLite
```

#### 核心後端實作
- **雙路徑 WebSocket 串流偵測（`backend/app/routers/ws.py`）**：連線建立後於記憶體維護累計對話緩衝（`buffer`），確保前後語境連續；每次收到逐字稿片段即透過 `risk_engine.py` 計算風險並即時回傳 `FAST_PATH_SIGNAL`，依分數區間（`0–29` 靜默監控、`30–59` 提醒通知、`60–100` 高風險警示與家屬聯防）觸發對應行為。較耗時的雲端鑑識分析則採節流控制並透過 `asyncio.Task` 非同步執行，資料庫寫入以 `asyncio.to_thread` 隔離，避免阻塞 FastAPI event loop。
- **四代理 XAI 鑑識與同格式降級機制（`xai_service.py`）**：透過 OpenAI-compatible 介面串接 `Llama-3-Taiwan-70B`，將證據結構化為四項分析模組：`CLCA`（辨識冒充機關，涵蓋地檢署、刑事局、健保署、金管會及境外用語「公安局」）、`FFLA`（識別匯款、ATM、OTP、釣魚連結並擷取銀行帳號）、`SEBA`（心理施壓與隔離話術）與 `TILA`（語氣緊迫度與 `red_flag_timeline` 原句時間軸）。針對外部端點逾時或離線情境，另外實作輸出相同 JSON Schema 的規則式分析器，確保前端解析與 API 契約不受影響。
- **情境式 AI 誘捕與 165 通報流程（`scambaiting.py`）**：提供 `/api/v1/scambaiting/start`、`/{code}/turn`、`/{code}/summary` 及 `/{code}/report-165` 端點。系統以退休長輩角色（「陳阿伯」）與詐騙者周旋，透過 slot-filling 狀態機追蹤尚未取得的關鍵情報（人頭銀行帳號、釣魚網址）並引導對方提供，最後彙整為通報摘要；同樣具備 LLM 與狀態機雙重路徑。
- **跨環境資料庫設計與自動化測試（`models.py`、`tests/test_api.py`）**：以 SQLAlchemy 2.0 建立 `users`、`family_relationships`、`detection_sessions`、`xai_reports`、`scambaiting_intel` 共 5 張核心資料表，採用 UUID 主鍵與 `CASCADE` 關聯，半結構化欄位透過 `JSON().with_variant(JSONB(), "postgresql")` 實作，使本地開發可直接運行 SQLite、正式環境無縫切換至 PostgreSQL JSONB。全系統涵蓋 `/analyze`、`/sessions`、`/metrics/24h`、`/family/{guardian_id}`、雙語設定（`zh-TW` / `en-US`）等 REST API，附有 12 項 `pytest` 自動化測試與完整技術文件（API、資料庫、架構與部署指南），並已部署於 Render 提供線上展示。

---

### 2. Lingora（Lingoa）｜AI 多語互動語言學習平台

| 專案資訊 | 內容 |
| --- | --- |
| **Repository** | [github.com/heliost2002/Lingoa](https://github.com/heliost2002/Lingoa) |
| **核心技術** | `Python` `FastAPI` `PostgreSQL 16` `SQLAlchemy` `JWT / bcrypt` `Ollama (Llama 3)` `Flutter` `Docker Compose` `Nginx` `AWS EC2 / ALB` `GitHub Actions` |

#### 專案背景與商業架構決策
多數語言學習工具以單字記憶或固定題庫為主，學習者難以銜接至真實口語對話。Lingora 將學習體驗拆分為四個核心模組：12 類主題自由對話、互動故事逐句閱讀與即時查詞、對齊歐洲語言框架（CEFR A1–C1）的結構化課程，以及即時文法與詞彙分析；並結合語音輸入（STT）與依 CEFR 等級調整語速的語音朗讀（TTS），支援英、繁中、日、韓、法、德、西、越共 8 種語言。

在架構規劃階段，考量對話、翻譯與文法批改屬於高頻 LLM 請求，若全面依賴商用雲端 API，隨使用量成長將面臨高昂 Token 成本與資料外流風險。因此系統採用自架 **Ollama（Llama 3）** 搭配 NVIDIA GPU 容器推論，並配置 `OLLAMA_KEEP_ALIVE=-1` 使模型常駐記憶體以消除冷啟動延遲。

#### 部署與流量架構
```text
Client (Flutter Web / Mobile)
   └── HTTPS ──► AWS ALB + ACM ──► EC2 Nginx (Port 80)
                                      ├── Static Files ──► Flutter Web Release
                                      └── /api/* ────────► FastAPI Container (Port 8000)
                                                              ├── PostgreSQL 16 (帳號 / 課程 / 語言偏好)
                                                              └── Ollama GPU Container (Port 11434)
```

#### 核心後端與維運實作
- **模組化後端與帳號驗證（`backend/app/`）**：依職責切分為 `modules/auth`、`modules/lessons`、`api/v1/routes/chat.py` 與 `shared/` 共用層。帳號模組透過 `SqlUserRepository` 封裝資料存取，完整實作 `/auth/register`、`/auth/login`、`/auth/me`、`/auth/change-password` 與 `/auth/delete`，採用 `bcrypt` 雜湊密碼與 `PyJWT` Bearer Token 驗證。服務啟動時會執行資料庫連線檢查，並自動補齊 `users` 資料表中的 `native_language`、`target_language` 與 `is_onboarded` 欄位。
- **兩階段 LLM 對話流程與 CJK 輸出品質控管（`routes/chat.py`）**：`POST /api/v1/chat` 會優先依據 JWT 對應的資料庫語言設定（payload 僅作為 fallback），以 `httpx` 呼叫 Ollama 進行兩階段生成：先將輸入翻譯為目標語言，再依 CEFR 等級提示（`_LEVEL_HINTS`）生成合適難度的導師回覆。針對繁體中文、日文與韓文實測中容易出現語氣過於書面或夾雜羅馬拼音的問題，後端導入了口語風格提示（`_CASUAL_STYLE_HINTS`）與原生文字約束（`_NATIVE_SCRIPT_HINTS`），於偵測輸出不符目標字元集時自動觸發轉換重試，並獨立輸出拼音輔助欄位（漢語拼音、romaji、Revised Romanization）。當 Ollama 異常或逾時時，統一回傳 `HTTP 502` 以利前端處理與問題追蹤。
- **容器化環境與 GitHub Actions CI/CD（`.github/workflows/`）**：分離 `docker-compose.dev.yml` 與 `docker-compose.prod.yml`（整合 FastAPI、PostgreSQL 16 與啟用 GPU 資源預留的 Ollama 服務）。CI 流程於每次 push / PR 自動執行後端相依套件安裝與模組匯入檢查、`flutter analyze`、Web 發行建置及 Compose 語法驗證；CD 流程設定 `cd-main` concurrency group 防止併發部署衝突，透過 SSH 更新 EC2 服務後以迴圈最多輪詢 40 次 `/health` 確認服務就緒，並同步建置與發布前端靜態檔案至 Nginx。此外，於 `docs/` 維護完整的繁中後端文件與維運 Runbook，涵蓋 502、401、DB 啟動競態與 ALB 503 的標準排查流程。

---

### 3. ESP8266 迷你智慧鋼琴｜嵌入式軟硬體整合與網頁互動系統

| 專案資訊 | 內容 |
| --- | --- |
| **Repository** | [github.com/heliost2002/EmbeddedSystemProject](https://github.com/heliost2002/EmbeddedSystemProject) |
| **核心技術** | `C++` `ESP8266 (Arduino / PlatformIO)` `LittleFS` `ESP8266WebServer` `RESTful API / JSON` `HTML / CSS / JavaScript` |

#### 專案特色與工程價值
相較於雲端後端環境，本專案將完整的前後端分離系統部署於記憶體與運算資源高度受限的 **ESP8266** 微控制器中。在單核心無多執行緒排程的限制下，系統必須同時處理實體按鍵掃描、軟體音訊合成、遊戲狀態更新與 HTTP 請求回應，提供了對底層時序控制、狀態機設計與通訊開銷最佳化的紮實實戰經驗。

#### 系統架構流
```text
實體 7 鍵輸入 (GPIO) ──┐
                       ├──► ESP8266 主迴圈 (非阻塞 FSM + ADSR 音訊合成) ──► 蜂鳴器 (GPIO 16)
瀏覽器 UI (Pure JS) ◄──┴──► ESP8266WebServer (Port 80, REST / JSON) ◄────► LittleFS (靜態檔案 .gz / 錄音檔)
```

#### 核心技術實作
- **非阻塞軟體音訊合成器（`src/main.cpp`、`include/piano_config.h`）**：整合 7 顆實體琴鍵（C–B，262 Hz–493 Hz）與蜂鳴器（GPIO 16）。為避免傳統 `delay()` 阻塞主迴圈導致按鍵漏判或網頁無回應，設計 `SynthState` 狀態結構與 `updateSynth(nowMs, nowUs)`，以毫秒與微秒時間戳記驅動音訊輸出，即時計算 **ADSR 音量包絡（`computeEnvelopeLevel`）** 與 **顫音效果（`vibPhase`）**，維持音色表現與系統即時回應。
- **多模式有限狀態機（FSM）管理**：系統支援手動彈奏、錄音回放、三階段教學（單音／隨機音符／完整歌曲）、10 題聽力測驗、內建歌曲播放、分段歌曲練習與三種難度的音符下落節奏遊戲。透過 `RunMode`、`TutorialPhase`、`PracticePhase` 與 `SpeedMode` 列舉搭配獨立狀態結構管理流程，模式切換時統一由 `stopAutoPlayers()` 與 `stopSynth()` 重置狀態，並於分段練習加入 `PRACTICE_PHRASE_CHANGE` 緩衝階段，防止樂句切換時的誤觸判定。
- **裝置端 HTTP Server 與 LittleFS 檔案管理**：於 ESP8266 上運行 `ESP8266WebServer`（Port 80），提供超過 20 支 RESTful JSON 端點（`/api/data`、`/note`、`/release`、`/status`、`/tutorial/*`、`/ear/*`、`/mozart/*`、`/practice/*`、`/record/*` 等）。前端靜態資源（`index.html`、`style.css`、`app.js`）燒錄於內建 **LittleFS** 檔案系統，由 `serveFileWithEncoding()` 優先提供 `.gz` 壓縮檔以降低 Flash 讀取與網路傳輸負載；錄音資料則以 `RecordEvent`（頻率與持續毫秒數）序列化寫入 LittleFS 保存與回放。前端以純 JavaScript 實作，搭配 `AbortController` 5 秒請求逾時保護與最佳化後的輪詢週期，維持低記憶體環境下的連線穩定度。

---

## 技術棧

| 技術領域 | 熟悉工具與實務經驗 |
| --- | --- |
| **後端與 API 開發** | Python、FastAPI、RESTful API、WebSocket、asyncio 非同步處理、JWT / bcrypt 身分驗證、pytest 自動化測試 |
| **資料庫與建模** | PostgreSQL（含 JSONB）、SQLAlchemy 2.0、SQLite、關聯式 Schema 設計與雙環境相容配置 |
| **AI / LLM 工程整合** | Ollama 地端推論部署、Hugging Face / OpenAI-compatible API、輸出驗證與重試機制、規則式 Fallback 降級設計、ONNX 推論流程整合 |
| **基礎設施與部署** | Docker / Docker Compose、Nginx 反向代理、GitHub Actions（CI/CD）、AWS EC2 / ALB、Render、健康檢查與維運 Runbook |
| **前端與嵌入式整合** | Flutter / Dart、HTML / CSS / JavaScript、C++（ESP8266 / PlatformIO / LittleFS） |

---

## 學歷與獲獎

- **國立臺中科技大學（National Taichung University of Science and Technology）** — 資訊工程系 學士（大四應屆畢業生）
- **僑務委員會「學行優良僑生獎學金」** — 連續兩年獲獎（113 學年、114 學年）
- **國立臺中科技大學 學期學業成績第 2 名** — 獲頒「前三名獎學金」（112 學年第 2 學期、114 學年第 1 學期）

---

## 開發原則

- **需求與邊界先行**：實作前先釐清業務目標、使用流程與例外邊界，避免過度設計或因規格模糊造成後期返工。
- **預設異常必然發生**：面對外部 API 逾時、資料庫啟動競態或資源受限裝置連線中斷等情境，將降級策略、逾時控制、健康檢查與明確錯誤碼納入基本架構。
- **文件即交付成果**：在專案中同步維護 API 規格、資料庫結構、部署步驟與排查手冊，提升團隊協作效率與系統長期可維護性。

---

## 聯絡方式

目前正在尋求 **Biz Engineer**、**Backend Engineer** 或 **AI 測試自動化** 相關職位，歡迎針對專案技術細節、後端架構或職務機會進一步交流：

- **Email**：[zhixiaoo10@gmail.com](mailto:zhixiaoo10@gmail.com)
- **GitHub**：[github.com/zhixiao10](https://github.com/zhixiao10)
- **線上作品展示**：[TrustCircle Live Demo](https://trustcircle-gufn.onrender.com/)
