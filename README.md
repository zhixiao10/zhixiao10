# 潘陳志孝（ZhiXiao）

你好，我是潘陳志孝，目前在找 **Biz Engineer（商務工程師）** 或 **Backend Engineer（後端工程師）** 的機會。

我平常寫程式比較習慣先搞清楚「這東西是給誰用、卡在哪裡、上線後怎麼維運」，再來決定要開什麼資料表、切幾支 API、要不要上雲端推論。這也是為什麼我同時投遞後端工程師與商務工程師的原因：我很享受把系統架構寫穩、把 API 跟資料庫設計乾淨，同時也很在意技術決策背後的成本、使用情境跟跨團隊溝通。

過去做過的專案以 **Python / FastAPI 後端開發、PostgreSQL / SQLAlchemy 資料庫設計、LLM 服務整合與 Docker / CI/CD 部署** 為主，也有寫過 Flutter 串接和 ESP8266 嵌入式系統。下面整理了三個比較具代表性的專案，把當時為什麼這樣設計、實作細節和踩過的坑都寫清楚，方便你直接了解我的開發方式。

---

## 專案作品詳細介紹

### 1. TrustCircle：即時防詐偵測、四代理鑑識與家屬聯防系統

- **程式碼**：[github.com/zhixiao10/TrustCircle](https://github.com/zhixiao10/TrustCircle)
- **線上展示**：[trustcircle-gufn.onrender.com](https://trustcircle-gufn.onrender.com/)
- **主要技術**：Python、FastAPI、WebSocket、SQLAlchemy 2.0、PostgreSQL（JSONB）/ SQLite、Llama-3-Taiwan-70B、Flutter、ONNX、pytest、Render

#### 為什麼做這個專案，以及產品面的取捨
台灣針對長輩的電話和簡訊詐騙，大多靠「地檢署、檢察官、監管帳戶、偵查不公開」這類話術在幾分鐘內製造恐慌。傳統靠事後通報更新黑名單，往往錢都匯出去了才攔截到。

設計 TrustCircle 時，我們把情境拆成三件事來解決：第一，通話或簡訊進來的當下就要能給出即時風險分數，而且不能因為等雲端 LLM 回應就卡住畫面；第二，不能只跳一個「這是詐騙」的紅字，要能把可疑句子跟理由拆出來，讓長輩跟家屬看得懂；第三，如果使用者真的進入高風險通話，要讓家屬端收得到狀態，甚至可以切換成 AI 代接來拖延時間、套出對方的人頭帳號或釣魚連結。

#### 後端架構與關鍵實作

**1. 雙路徑即時偵測（WebSocket 快路徑 + 節流雲端分析）**  
在 `backend/app/routers/ws.py` 裡實作了 `/ws/v1/stream-detect` 端點。前端把通話逐字稿一段一段送進來後，後端會先累積在該通連線的 `buffer` 裡，讓語境可以連貫起來，馬上跑一次本地規則評分（`risk_engine.py`），立刻回傳 `FAST_PATH_SIGNAL` 給前端更新風險分數、顏色和警示層級：
- **0–29 分**：靜默監控，不打擾使用者操作
- **30–59 分**：跳出提醒通知，背景開始緩衝紀錄
- **60 分以上**：觸發高風險警示介面（Overlay HUD）與掛斷引導，同時連動家屬警示設定

比較耗時的多代理 LLM 鑑識分析（`run_llm_forensics`）則用節流機制開背景 `asyncio.Task` 非同步執行，資料庫寫入也包進 `asyncio.to_thread` 避免阻塞 FastAPI 的 event loop，算完再透過同一條 WebSocket 主動推 `XAI_REPORT` 回去。

**2. 四代理 XAI 分析與「同格式離線降級（Fallback）」**  
雲端鑑識走 OpenAI-compatible 介面串接 `Llama-3-Taiwan-70B`，把詐騙證據拆成四個角色回傳固定 JSON 結構：
- `CLCA`：辨識冒充的公家機關或單位（像是地檢署、刑事局、健保署、金管會、監理站，甚至抓出台灣根本不會用的「公安局」這類境外用語）
- `FFLA`：抓出金流與高風險要求（監管帳戶、ATM、點數、OTP、釣魚連結，並用正規表達式抽出銀行帳號）
- `SEBA`：分析心理施壓手段（偵查不公開、恐嚇收押、隔離家屬）
- `TILA`：評估語氣緊迫程度（`urgency_rating`）與時間軸上的高風險原句（`red_flag_timeline`）

這段比較重要的工程考量是降級機制。因為推論端點可能逾時、或者展示環境沒放 `HF_API_TOKEN`，所以另外寫了一套完整的規則式分析器當 fallback，輸出欄位跟 LLM 版本維持一模一樣的 JSON Schema。這樣就算完全離線，前端畫面跟 API 契約也不會爆掉。

**3. 情境式 AI 誘捕對話（Scambaiting）**  
針對高風險來電，後端提供 `/api/v1/scambaiting/start`、`/{code}/turn`、`/{code}/summary` 和 `/{code}/report-165` 一整套流程。系統會扮演 72 歲退休長輩「陳阿伯」，根據詐騙方剛講的話回應，刻意用找老花眼鏡、操作網銀很慢這類對話拖延時間，再透過 slot-filling 狀態機追蹤還沒拿到的「人頭銀行與帳號」或「釣魚網址」並引導對方說出來，最後整理成可回報 165 反詐騙的摘要。這段同樣做了 LLM 與狀態機兩層實作，就算沒開外部 API 也能完整跑完流程。

**4. 資料庫模型、API 設計與測試**  
資料庫用 SQLAlchemy 2.0 建了 5 張表：`users`、`family_relationships`、`detection_sessions`、`xai_reports`、`scambaiting_intel`，全部採 UUID 主鍵並設好 `CASCADE` 關聯。裡面像快訊摘要、XAI 報告和誘捕情報這類半結構化欄位，刻意用 `JSON().with_variant(JSONB(), "postgresql")` 來定義，讓開發階段用 SQLite 零設定就能啟動，部署到正式環境換成 PostgreSQL 就會自動切換成原生 `JSONB`。

除了 WebSocket 之外，REST API（`/api/v1/*`）也涵蓋了單次分析（`/analyze`）、歷史紀錄查詢與清除（`/sessions`）、24 小時各通路統計（`/metrics/24h`）、家屬看板（`/family/{guardian_id}`）與雙語偏好切換（`zh-TW` / `en-US`）。專案內附了 12 支 `pytest` 自動化測試驗證風險分數邊界、WebSocket 串流、誘捕流程與回應格式，並把 API 參考、資料庫 Schema、Flutter 架構和部署方式都寫成獨立文件，目前也已部署在 Render 上可以直接打開試用。

---

### 2. Lingora（Lingoa）：AI 多語互動學習平台

- **程式碼**：[github.com/heliost2002/Lingoa](https://github.com/heliost2002/Lingoa)
- **主要技術**：Python、FastAPI、PostgreSQL 16、SQLAlchemy、JWT / bcrypt、Ollama（Llama 3）、Flutter、Docker Compose、Nginx、AWS EC2 + ALB、GitHub Actions

#### 產品脈絡與成本思考
做 Lingora 的起點很單純：身邊很多人背了很多單字，真的要開口聊天還是講不出來。所以系統沒有做成傳統題庫，而是分成四個使用模式：12 種生活與職場類別的自由主題對話、可以隨點查字的互動故事閱讀、對齊歐洲語言框架（CEFR A1–C1）的階梯式課程，以及即時文法分析與改錯，並搭配語音轉文字（STT）和依 CEFR 等級調整語速的朗讀（TTS），支援英文、繁中、日文、韓文、法文、德文、西班牙文、越南文等多語切換。

商業跟維運面上一個很大的決定是「LLM 要不要直接叫外部付費 API」。語言學習平台每一次對話、翻譯、文法糾錯都是高頻呼叫，如果全打商業 API，流量起來後每個月的 token 費用會很難控管，也會有使用者對話資料外送的疑慮。因此這個架構改走地端自架 **Ollama（Llama 3）**，搭配 NVIDIA GPU 容器部署，並設定 `OLLAMA_KEEP_ALIVE=-1` 讓模型常駐記憶體，省去每次冷啟動載入的時間。

#### 後端架構與踩坑紀錄

**1. 模組化分層與身分驗證**  
後端程式放在 `backend/app/`，依照職責拆成 `modules/auth`、`modules/lessons`、`api/v1/routes/chat.py` 以及 `shared/`（設定檔、DB session、JWT 工具）。帳號系統完整實作註冊（`/auth/register`）、登入（`/auth/login`）、個人資料（`/auth/me`）、修改密碼（`/auth/change-password`）和刪除帳號（`/auth/delete`），密碼用 `bcrypt` 雜湊，身分驗證走 `PyJWT` Bearer Token，資料存取層則以 `SqlUserRepository` 抽離出來。服務啟動時除了檢查資料庫連線，還會自動確認 `users` 表有沒有 `native_language`、`target_language`、`is_onboarded` 等欄位，減少不同開發環境剛拉下來就缺欄位報錯的狀況。

**2. 兩階段 LLM 對話流程與 CJK 輸出修正**  
`POST /api/v1/chat` 是整個後端最複雜的一支 API。收到請求後，後端會先從 JWT 查資料庫裡該使用者的母語與目標語言（request payload 只當備援），接著透過 `httpx` 對 Ollama 做兩階段生成：先把使用者輸入的句子翻成目標語言，再依對方的 CEFR 等級（A1–C1）用導師口吻產生對應難度的簡短回覆。

實際測試繁體中文、日文、韓文時遇到兩個很真實的問題：一是模型容易寫出很像課本的僵硬語氣，二是偶爾會在主回覆裡偷塞羅馬拼音或漢語拼音。後來我們在後端針對 `zh-Hant`、`ja`、`ko` 補了口語風格提示（`_CASUAL_STYLE_HINTS`）與原生文字限制（`_NATIVE_SCRIPT_HINTS`），並在偵測到輸出不符合原生字元時自動觸發一次強制轉換重試；同時把拼音獨立拆成 `translated_prompt_phonetic` 與 `reply_phonetic` 欄位（繁中給漢語拼音、日文給 romaji、韓文給 Revised Romanization），讓前端排版跟發音輔助都能穩定顯示。如果 Ollama 斷線或逾時，後端會統一轉成 `HTTP 502` 並附上可排查的錯誤訊息。

**3. Docker 容器化、AWS 部署與 GitHub Actions CI/CD**  
環境切分為 `docker-compose.dev.yml`（開發熱重載）與 `docker-compose.prod.yml`（FastAPI 後端 + PostgreSQL 16 + 啟用 NVIDIA GPU 的 Ollama 容器）。正式機流量走 `AWS ALB + ACM（HTTPS） → EC2 Nginx（Port 80）`，由 Nginx 直接吐 Flutter Web 靜態檔案，並把 `/api/` 反向代理到 `127.0.0.1:8000`，ALB Target Group 則定期打 `/health` 做健康檢查。

自動化部署透過 `.github/workflows/ci.yml` 與 `cd.yml` 串起來：每次推 PR 會先跑後端 import 檢查、Flutter 靜態分析、Web 建置與 Compose 語法驗證；合併到 `main` 後，CD workflow 會鎖定 `cd-main` concurrency group 防止併發覆蓋，透過 SSH 進 EC2 拉最新程式碼、重建容器，並且用迴圈最多輪詢 40 次 `/health` 確認後端真的起來了才算部署成功。另外也在 `docs/` 裡寫了一整套繁中後端文件與維運 Runbook，整理 502、401、DB 啟動競態、ALB 503 的實際排查步驟。

---

### 3. ESP8266 迷你智慧鋼琴：嵌入式軟硬體整合與網頁控制系統

- **程式碼**：[github.com/heliost2002/EmbeddedSystemProject](https://github.com/heliost2002/EmbeddedSystemProject)
- **主要技術**：C++、ESP8266（Arduino / PlatformIO）、LittleFS、ESP8266WebServer、RESTful API / JSON、HTML / CSS / JavaScript

#### 在資源受限環境裡做前後端分離的收穫
前面兩個專案跑在雲端伺服器或 Docker 上，資源相對寬裕；這個專案則是直接把整個系統塞進一顆記憶體跟算力都很有限的 **ESP8266** 微控制器裡。寫完這個專案最大的收穫，是對「非阻塞程式設計、狀態管理、HTTP 輪詢開銷跟低層級除錯」有了非常具體的體感。

#### 系統拆解與技術細節

**1. 非阻塞軟體音訊合成器（ADSR 包絡 + 顫音）**  
硬體端接了 7 顆實體琴鍵（對應 C–B，262 Hz 到 493 Hz）和一顆蜂鳴器（GPIO 16），程式用 PlatformIO 以 C++ 開發。在微控制器上如果直接用 `delay()` 控制音符長度，整個按鍵掃描跟 HTTP 伺服器都會直接卡死。因此我們在 `src/main.cpp` 裡設計了 `SynthState` 結構和 `updateSynth(nowMs, nowUs)`，完全靠毫秒與微秒時間戳記驅動主迴圈，在發聲的同時即時計算 **ADSR 音量包絡（`computeEnvelopeLevel`）** 與 **顫音效果（`vibPhase`）**，不阻塞網路連線也不會漏掉按鍵事件。

**2. 多模式有限狀態機設計**  
一台小鋼琴要支援手動彈奏、錄音回放、三階段教學（單音／隨機音符／完整歌曲）、10 題聽力測驗、內建歌曲播放、分段歌曲練習和三種難度的音符下落節奏遊戲，如果全部寫成一堆全域旗標很容易互撞。專案裡用清楚的列舉（`RunMode`、`TutorialPhase`、`PracticePhase`、`SpeedMode`）搭配各自獨立的狀態結構管理，每次切換模式都會統一呼叫 `stopAutoPlayers()` 與 `stopSynth()` 清乾淨舊狀態；像分段練習模式就特地拆出 `PRACTICE_PHRASE_CHANGE` 等待階段，避免換句時把使用者的前一個按鍵誤判成下一句的錯誤輸入。

**3. 裝置端 HTTP Server、REST API 與 LittleFS 檔案系統**  
ESP8266 本身就是後端，在 Port 80 開了 `ESP8266WebServer`，對外提供超過 20 支 RESTful API（包含初始化資料 `/api/data`、琴鍵觸發 `/note` 與 `/release`、系統狀態 `/status`、以及 `/tutorial/*`、`/ear/*`、`/mozart/*`、`/practice/*`、`/record/*` 等控制端點），統一用 JSON 交換狀態。

前端介面（`index.html`、`style.css`、`app.js`）直接燒錄在板子內建的 **LittleFS** 檔案系統裡，由 `serveFileWithEncoding()` 負責讀取與回傳，並優先提供 `.gz` 壓縮檔來減少 Flash 讀取與傳輸負擔；使用者錄下的演奏也會轉成 `RecordEvent`（頻率 + 持續毫秒數）寫進 LittleFS 保存與回放。瀏覽器端則刻意不裝框架、用純 JS 搭配 `AbortController` 設 5 秒逾時與調校過的輪詢間隔，避免把微控制器的連線打爆。

---

## 技術能力整理

| 面向 | 實際用過的技術與工具 |
| --- | --- |
| **後端開發** | Python、FastAPI、RESTful API 設計、WebSocket 即時通訊、asyncio 非同步任務、JWT / bcrypt 身分驗證、pytest |
| **資料庫** | PostgreSQL（含 JSONB）、SQLAlchemy 2.0、SQLite、關聯建模與跨環境相容設計 |
| **AI / LLM 整合** | Ollama（地端部署）、Hugging Face / OpenAI-compatible API、Prompt 輸出防呆與重試、規則式 Fallback 降級設計、ONNX 推論整合 |
| **部署與維運** | Docker / Docker Compose、Nginx 反向代理、GitHub Actions（CI/CD）、AWS EC2 / ALB、Render、健康檢查與 Runbook 撰寫 |
| **前端與跨領域** | Flutter / Dart、HTML / CSS / JavaScript、C++（ESP8266 / PlatformIO / LittleFS） |

---

## 我在意的開發細節

- **先把問題和邊界講清楚**：動手前習慣先畫出資料流、狀態轉換和異常情境，確認這個功能要解的到底是技術問題還是流程問題。
- **系統要能承受「不照劇本走」**：外部 LLM 可能會逾時、剛上線時資料庫可能還沒 ready、微控制器連線可能中斷或沒回應，所以寫後端時會把 fallback、health check、timeout 跟清楚的錯誤碼當成基本配備。
- **文件是寫給未來的自己跟隊友看的**：API 怎麼打、環境變數有哪些、502 或 401 要從哪裡查，寫進 repo 裡就能幫團隊省下很多來回確認的時間。

---

## 聯絡與交流

目前正在尋找 **Biz Engineer** 與 **Backend Engineer** 的職位機會。如果你對上面的專案實作有興趣，或想聊聊後端架構、AI 系統整合與產品開發，歡迎直接透過 GitHub 聯絡我：

- **GitHub**：[github.com/zhixiao10](https://github.com/zhixiao10)
- **線上展示**：[TrustCircle Live Demo](https://trustcircle-gufn.onrender.com/)
