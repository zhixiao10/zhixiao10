# ZhiXiao（潘陳志孝）

**Biz Engineer｜Backend Engineer｜AI & Test Automation**

**English** · [繁體中文](README.zh-TW.md)

Final-year Computer Science student at **National Taichung University of Science and Technology (NUTC)** focusing on **Python / FastAPI backend architecture, relational database design, LLM service integration, automated testing (pytest), and Docker / CI/CD deployment**.

[Role Alignment](#role-alignment) · [Projects](#projects) · [Technical Stack](#technical-stack) · [Education & Honors](#education--honors) · [Contact](#contact)

---

## About Me

Hi, I'm **ZhiXiao (潘陳志孝)**, a final-year CSIE undergraduate looking for **Biz Engineer**, **Backend Engineer**, or **AI Automation Test Engineer** opportunities.

Before writing code, I like to clarify the real user workflow, operational costs, and failure boundaries—then design clean data models, API contracts, and fallback mechanisms around them. My project work spans real-time WebSocket backends, self-hosted GPU LLM pipelines, containerized CI/CD on AWS EC2, and memory-constrained embedded HTTP servers. I value production reliability, clear engineering documentation, and bridging technical decisions with product and business goals.

---

## Role Alignment

| Target Role | Core Strengths & Project Proof |
| --- | --- |
| **Backend Engineer** | Modular Python / FastAPI services, RESTful API & WebSocket streaming, PostgreSQL (JSONB) / SQLAlchemy 2.0 modeling, JWT / bcrypt authentication, async LLM orchestration with offline fallbacks, automated testing (`pytest`), and Docker Compose / Nginx / AWS EC2 & ALB / GitHub Actions CI/CD. |
| **Biz Engineer** | Grounding technical architecture in user pain points and unit economics—such as tiered anti-scam alerts and family guardian workflows for elderly users in Taiwan, or replacing commercial per-token LLM APIs with self-hosted Ollama GPU inference to control operating cost and data privacy. Comfortable turning ambiguous requirements into clear API specs, runbooks, and live demos. |

---

## Projects

### 1. TrustCircle｜Real-Time Omnichannel Scam Detection & Multi-Agent XAI Platform

| Info | Details |
| --- | --- |
| **Repository** | [github.com/zhixiao10/TrustCircle](https://github.com/zhixiao10/TrustCircle) |
| **Live Demo** | [trustcircle-gufn.onrender.com](https://trustcircle-gufn.onrender.com/) |
| **Tech Stack** | `Python` `FastAPI` `WebSocket` `SQLAlchemy 2.0` `PostgreSQL (JSONB)` `SQLite` `Llama-3-Taiwan-70B` `Flutter` `ONNX` `pytest` `Render` |

#### Problem Context & Product Trade-Offs
Telecom and SMS scams targeting older adults in Taiwan often rely on urgent judicial-impersonation scripts (prosecutors' offices, frozen accounts, confidentiality threats) within minutes—making post-incident blacklists too late to intervene.

TrustCircle was designed around three practical requirements: real-time risk scoring that never blocks on cloud LLM latency, explainable forensic evidence that both elders and family guardians can understand, and full graceful degradation when cloud inference keys are absent or external endpoints time out.

#### System Data Flow
```text
Flutter App (Voice Transcript / SMS / URL)
   ├── WebSocket (/ws/v1/stream-detect) ──► Deterministic Risk Scorer ──► FAST_PATH_SIGNAL
   │                                       └── Throttled Async Task ────► Llama-3-Taiwan-70B / Rule-Based Fallback ──► XAI_REPORT
   └── REST API (/api/v1/*) ──────────────► Sessions / 24h Metrics / Family Shield / AI Scambaiting ──► PostgreSQL / SQLite
```

#### Key Backend Implementation
- **Dual-Path WebSocket Streaming (`backend/app/routers/ws.py`)**: Maintains a per-connection cumulative transcript buffer so call context builds continuously. Each chunk is scored immediately via `risk_engine.py` and returned as a `FAST_PATH_SIGNAL` across three risk tiers (`0–29` silent monitoring, `30–59` warning toast, `60–100` overlay HUD & guardian alert). Heavy LLM forensics runs asynchronously in throttled `asyncio.Task` jobs, with database writes offloaded via `asyncio.to_thread` to keep the FastAPI event loop non-blocking.
- **4-Agent XAI Forensics & Identical-Schema Offline Fallback (`xai_service.py`)**: Integrates `Llama-3-Taiwan-70B` via an OpenAI-compatible client to categorize evidence into `CLCA` (authority impersonation, including detecting non-Taiwanese agency terms), `FFLA` (financial/OTP/phishing demands and bank account extraction), `SEBA` (psychological isolation tactics), and `TILA` (urgency scoring + `red_flag_timeline`). A deterministic offline rule engine emits the exact same JSON schema when `HF_API_TOKEN` is unset or inference fails, preserving strict API contract stability.
- **Stateful AI Scambaiting & 165 Reporting (`scambaiting.py`)**: Exposes `/api/v1/scambaiting/start`, `/{code}/turn`, `/{code}/summary`, and `/{code}/report-165`. Role-plays an elderly retiree persona with a slot-filling state machine to stall scammers and elicit missing mule bank accounts or phishing URLs for 165 anti-fraud reporting, backed by both LLM and deterministic fallback paths.
- **Dual-Environment Database & Automated Testing (`models.py`, `tests/test_api.py`)**: Modeled 5 core SQLAlchemy 2.0 tables (`users`, `family_relationships`, `detection_sessions`, `xai_reports`, `scambaiting_intel`) using UUID primary keys, `CASCADE` relations, and `JSON().with_variant(JSONB(), "postgresql")` so local dev runs zero-config on SQLite while production uses native PostgreSQL JSONB. Includes 12 `pytest` tests covering risk boundaries, WebSocket streaming, scambaiting lifecycle, and API contracts, along with full API/DB/deployment docs and a live Render deployment.

---

### 2. Lingora (Lingoa)｜AI Multilingual Interactive Language Learning Platform

| Info | Details |
| --- | --- |
| **Repository** | [github.com/heliost2002/Lingoa](https://github.com/heliost2002/Lingoa) |
| **Tech Stack** | `Python` `FastAPI` `PostgreSQL 16` `SQLAlchemy` `JWT / bcrypt` `Ollama (Llama 3)` `Flutter` `Docker Compose` `Nginx` `AWS EC2 / ALB` `GitHub Actions` |

#### Product Context & Infrastructure Trade-Offs
Many language apps focus on rote flashcards without bridging learners into live conversation. Lingora organizes practice into four core modes—topic-based free chat across 12 categories, interactive stories with instant word lookup, CEFR-leveled (`A1–C1`) guided lessons, and real-time grammar correction—with voice input/output (STT / TTS) across 8 languages (English, Traditional Chinese, Japanese, Korean, French, German, Spanish, and Vietnamese).

Because chat, translation, and grammar feedback generate high-frequency LLM calls, relying solely on commercial token APIs creates unpredictable recurring costs and privacy concerns. We self-hosted **Ollama (Llama 3)** inside NVIDIA GPU-enabled Docker containers with `OLLAMA_KEEP_ALIVE=-1` to keep the model warm in VRAM and eliminate cold-start latency.

#### Production & Traffic Architecture
```text
Client (Flutter Web / Mobile)
   └── HTTPS ──► AWS ALB + ACM ──► EC2 Nginx (Port 80)
                                      ├── Static Assets ──► Flutter Web Release
                                      └── /api/* ─────────► FastAPI Container (Port 8000)
                                                              ├── PostgreSQL 16 (Auth / Lessons / Preferences)
                                                              └── Ollama GPU Container (Port 11434)
```

#### Key Backend & DevOps Implementation
- **Modular Backend & Authentication (`backend/app/`)**: Separated into `modules/auth`, `modules/lessons`, `api/v1/routes/chat.py`, and `shared/`. Implemented full account lifecycle endpoints (`/auth/register`, `/auth/login`, `/auth/me`, `/auth/change-password`, `/auth/delete`) with `SqlUserRepository`, `bcrypt` hashing, and `PyJWT` Bearer tokens. Startup hooks verify DB connectivity and ensure onboarding columns (`native_language`, `target_language`, `is_onboarded`) exist.
- **Two-Stage Chat Pipeline & CJK Output Guardrails (`routes/chat.py`)**: `POST /api/v1/chat` resolves user language settings from PostgreSQL via JWT (payload as fallback) and executes two-stage Ollama inference via `httpx`: translating the user prompt, then generating a CEFR-calibrated tutor reply (`_LEVEL_HINTS`). To address real-world LLM drift on CJK outputs (`zh-Hant`, `ja`, `ko`), added conversational style prompts (`_CASUAL_STYLE_HINTS`), native-script validation with automatic conversion retries (`_NATIVE_SCRIPT_HINTS`), separate phonetic fields (Pinyin, romaji, Revised Romanization), and unified `HTTP 502` upstream error handling.
- **Containerization & GitHub Actions CI/CD (`.github/workflows/`)**: Split `docker-compose.dev.yml` and `docker-compose.prod.yml` (FastAPI + PostgreSQL 16 + GPU-reserved Ollama). CI validates backend dependency installation/import smoke checks, `flutter analyze`, Flutter Web builds, and Compose configs on every push/PR. CD uses a `cd-main` concurrency lock to prevent overlapping deploys, updates EC2 over SSH, polls `/health` up to 40 times to verify recovery, deploys static Web assets to Nginx, and is documented with a Traditional Chinese ops runbook covering `502`, `401`, DB startup race conditions, and ALB `503` troubleshooting.

---

### 3. ESP8266 Smart Mini Piano｜Embedded Hardware-Software System & Web Controller

| Info | Details |
| --- | --- |
| **Repository** | [github.com/heliost2002/EmbeddedSystemProject](https://github.com/heliost2002/EmbeddedSystemProject) |
| **Tech Stack** | `C++` `ESP8266 (Arduino / PlatformIO)` `LittleFS` `ESP8266WebServer` `RESTful API / JSON` `HTML / CSS / JavaScript` |

#### Engineering Highlights
Unlike cloud servers, building a complete client-server interactive application inside a single-core, memory-constrained **ESP8266** microcontroller requires strict non-blocking execution, disciplined state management, and careful HTTP payload and polling budgets.

#### System Flow
```text
7 Physical Keys (GPIO) ──┐
                         ├──► ESP8266 Main Loop (Non-Blocking FSM + ADSR Synth) ──► Buzzer (GPIO 16)
Browser UI (Vanilla JS) ◄┴──► ESP8266WebServer (Port 80, REST / JSON) ◄──────────► LittleFS (.gz Assets & Recordings)
```

#### Key Technical Implementation
- **Non-Blocking Software Audio Synthesizer (`src/main.cpp`, `include/piano_config.h`)**: Integrates 7 physical keys (C–B, 262–493 Hz) and a buzzer (GPIO 16). Instead of `delay()` calls that freeze key scanning and HTTP handling, `SynthState` and `updateSynth(nowMs, nowUs)` drive synthesis from millisecond/microsecond timestamps with real-time **ADSR envelope shaping (`computeEnvelopeLevel`)** and **vibrato (`vibPhase`)**.
- **Multi-Mode Finite State Machines**: Coordinates 8 modes (manual play, recording playback, 3-level tutorials, 10-question ear training, built-in song playlist, phrase-by-phrase song practice, and a 3-difficulty falling-notes rhythm game) through explicit enums (`RunMode`, `TutorialPhase`, `PracticePhase`, `SpeedMode`) and unified teardown (`stopAutoPlayers()`, `stopSynth()`), including a dedicated `PRACTICE_PHRASE_CHANGE` wait state to prevent accidental mis-hits between phrases.
- **Embedded HTTP Server & LittleFS Storage**: Serves 20+ RESTful JSON endpoints on `ESP8266WebServer` (`/api/data`, `/note`, `/release`, `/status`, `/tutorial/*`, `/ear/*`, `/mozart/*`, `/practice/*`, `/record/*`). Hosts static UI files from onboard **LittleFS** with automatic `.gz` serving (`serveFileWithEncoding()`) to reduce flash/network overhead, and persists user recordings as `RecordEvent` entries for replay. The vanilla JS frontend uses 5-second `AbortController` timeouts and tuned polling intervals to keep connections reliable on low RAM.

---

## Technical Stack

| Category | Technologies & Experience |
| --- | --- |
| **Backend & Testing** | Python, FastAPI, RESTful APIs, WebSockets, asyncio, JWT / bcrypt, `pytest` Automated Testing |
| **Databases** | PostgreSQL (JSONB), SQLAlchemy 2.0, SQLite, Relational Schema Design & Dual-Env Compatibility |
| **AI & LLM Systems** | Self-Hosted Ollama, OpenAI-Compatible / Hugging Face APIs, Output Validation & Retries, Rule-Based Fallbacks, ONNX |
| **Infrastructure & CI/CD** | Docker / Docker Compose, Nginx Reverse Proxy, GitHub Actions (CI/CD), AWS EC2 / ALB, Render, Health Checks & Ops Runbooks |
| **Frontend & Embedded** | Flutter / Dart, HTML / CSS / JavaScript, C++ (ESP8266 / PlatformIO / LittleFS) |

---

## Education & Honors

- **National Taichung University of Science and Technology (NUTC)** — B.S. in Computer Science & Information Engineering *(Final-Year Student)*
- **OCAC Scholarship for Outstanding Overseas Chinese Students** — Awarded 2 consecutive academic years *(AY 2024–2025, 2025–2026 / 113 & 114學年)*
- **NUTC Academic Excellence Award** — Ranked 2nd in Term Academic Performance & awarded Top-3 Scholarship twice *(Spring 2024 & Fall 2025 / 112-2 & 114-1)*

---

## Engineering Principles

- **Clarify requirements and failure modes first:** Align on business goals, user flows, and edge cases before committing to architecture to minimize rework.
- **Design for real-world faults:** Treat upstream LLM timeouts, DB startup races, and unstable client links as expected—build fallbacks, timeouts, health checks, and clear error codes into the baseline.
- **Treat documentation as part of the product:** Maintain API references, database schemas, deployment configs, and troubleshooting runbooks alongside code so teammates and stakeholders stay aligned.

---

## Contact

Currently seeking **Biz Engineer**, **Backend Engineer**, or **AI Automation Test Engineer** opportunities. Feel free to reach out:

- **Email:** [zhixiaoo10@gmail.com](mailto:zhixiaoo10@gmail.com)
- **GitHub:** [github.com/zhixiao10](https://github.com/zhixiao10)
- **Live Demo:** [TrustCircle Live Demo](https://trustcircle-gufn.onrender.com/)
