繁體中文 | [English](README.en.md)

# OmniFlow 商業資料同步 Demo

一個 FastAPI 服務，展示如何**設計並實作 API 串接流程，把各系統連起來，更可靠地同步商業資料**。

這個 repo 刻意定位成**商業資料同步／流程編排服務**，不是聊天機器人專案。AI 補充資訊只是整個流程中的一個階段；整個流程會驗證送進來的資料、統一格式、觸發工作流程、把更新送到下游，並保存執行紀錄供事後檢查。

![Demo 操作台預覽](docs/demo-ui-preview.png)

---

## 為什麼做這個專案

團隊在工具之間搬資料，常常用很脆弱的方式：

- 客服單被人工複製到 Slack 或問題追蹤系統
- 潛在客戶名單匯出成試算表，再手動補資料
- webhook 邏輯散落在各種腳本、自動化工具和後端服務裡
- 加上 AI 補充資訊時，沒有驗證、追蹤 ID、備援機制或防重送保護

OmniFlow 示範比較好的做法：

1. 透過穩定的 REST API 接收資料
2. 驗證並統一請求格式
3. 用選定的 AI 服務補充資料
4. 首選的服務失敗時，改用另一個
5. 觸發 n8n 工作流程或一般 webhook
6. 把結果送到下游各個連接器
7. 在 SQLite 保存同步狀態、追蹤資訊與失敗細節

---

## 這個 repo 展示什麼

- 串接／流程編排後端的 FastAPI 架構
- OpenAI／Anthropic／Gemini／Mock 的服務抽象層
- 服務備援，讓外部依賴更安全
- 以 webhook 為基礎、和 n8n 搭配的流程編排
- Slack／GitHub／Sheets／自訂 webhook 的連接器模式
- 冪等處理，減少重複同步
- 附追蹤 ID 的執行紀錄保存
- 由同一個後端提供的靜態前端 demo 操作台
- 可直接放上 GitHub 的專案骨架，含 CI、Docker、測試、文件與範例資料

---

## Demo 使用情境

### 客服單同步

上游系統把一張客服單送進 API。

這個服務會：

1. 驗證請求內容
2. 產生或沿用冪等鍵（idempotency key）
3. 用指定的 AI 服務補充客服單資訊
4. 第一個服務失敗時改用備援
5. 把結果整理成一致的商業資料格式
6. 觸發 n8n 工作流程或 webhook
7. 視需要送到各個連接器
8. 保存成功或失敗的細節供事後檢查

---

## Demo 介面

這個版本附一個輕量的瀏覽器介面，直接由 FastAPI 提供。

### 可用的頁面

- `GET /demo`：互動式 demo 操作台
- `GET /docs`：Swagger UI
- `GET /health`：基本健康檢查

### Demo 操作台能做什麼

- 載入範例客服單或潛在客戶資料
- 切換 AI 服務
- 送出同步請求給後端
- 顯示整理後的回應 JSON
- 重送同一個請求，示範冪等效果
- 從 SQLite 載入最近的執行紀錄

這樣在本機很容易執行，因為**不需要另外建置前端**。

---

## 架構

![架構圖](docs/architecture.png)

## 流程時序

![時序圖](docs/sequence-diagram.png)

---

## 主要的可靠性設計

### 1. 冪等
如果同一個 `idempotency_key` 再送一次，而且先前那次成功了，API 會直接回傳保存的結果，不會在下游重複更新。

### 2. 服務備援
如果指定的服務失敗，路由會依備援順序繼續嘗試。例如：

- 指定的服務：`openai`
- 備援順序：`mock, anthropic, gemini`
- 實際使用的服務：`mock`

回應裡會列出指定的服務、每次嘗試、最後使用的服務，以及是否啟用了備援。

### 3. 可追蹤
每次同步都有一個 `trace_id`，存在 SQLite，之後可以透過 `GET /api/v1/sync/runs` 或 `GET /api/v1/sync/runs/{trace_id}` 查看。

### 4. 優雅降級
如果沒有設定 n8n，就跳過工作流程這一步，不會讓整個 demo 當掉。

---

## Repo 結構

```text
omniflow-business-sync-demo/
├─ .github/workflows/ci.yml
├─ app/
│  ├─ api/
│  ├─ connectors/
│  ├─ core/
│  ├─ db/
│  ├─ providers/
│  ├─ schemas/
│  ├─ services/
│  ├─ static/demo/
│  └─ main.py
├─ data/
│  ├─ sample_ticket_request.json
│  ├─ sample_lead_request.json
│  └─ sample_tickets.json
├─ docs/
│  ├─ api_examples.md
│  ├─ architecture.png
│  ├─ demo-ui-preview.png
│  └─ sequence-diagram.png
├─ tests/
├─ workflows/
│  ├─ customer_ticket_sync_payload.json
│  └─ n8n_ticket_triage_workflow.json
├─ .env.example
├─ Dockerfile
├─ docker-compose.yml
├─ Makefile
├─ pytest.ini
├─ requirements.txt
├─ README.en.md
└─ README.md
```

---

## 主要端點

### 診斷

```bash
GET /health
GET /api/v1/sync/providers
GET /api/v1/sync/runs
GET /api/v1/sync/runs/{trace_id}
```

### 同步流程

```bash
POST /api/v1/sync/ticket
POST /api/v1/sync/lead
```

---

## 請求範例

```json
{
  "source_system": "zendesk",
  "source_record_id": "TICKET-10021",
  "record_type": "ticket",
  "provider": "openai",
  "idempotency_key": "ticket-10021-v1",
  "payload": {
    "customer_name": "Ava Chen",
    "customer_email": "ava@example.com",
    "subject": "Double charge on invoice",
    "description": "I was billed twice after upgrading the subscription.",
    "priority_hint": "high"
  }
}
```

### 啟用備援時的回應範例

```json
{
  "status": "success",
  "trace_id": "2f8a4b1f7d0f",
  "idempotent_replay": false,
  "normalized_record": {
    "record_type": "ticket",
    "source_system": "zendesk",
    "source_record_id": "TICKET-10021",
    "summary": "I was billed twice after upgrading the subscription.",
    "category": "billing",
    "priority": "high",
    "recommended_actions": [
      "notify_support",
      "create_issue",
      "log_to_sheet"
    ],
    "raw_enrichment": {
      "provider": "mock",
      "mode": "heuristic-demo",
      "requested_provider": "openai",
      "provider_attempts": [
        {
          "provider": "openai",
          "status": "failed",
          "error": "OPENAI_API_KEY is not configured."
        },
        {
          "provider": "mock",
          "status": "success"
        }
      ],
      "provider_used": "mock",
      "fallback_used": true
    }
  },
  "downstream": {
    "workflow": {
      "status": "skipped",
      "reason": "N8N_WEBHOOK_URL not configured"
    },
    "connectors": []
  }
}
```

---

## 快速開始

### 1. 本機環境

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

### 2. 打開應用程式

- Demo 操作台：`http://127.0.0.1:8000/demo`
- Swagger UI：`http://127.0.0.1:8000/docs`

### 3. 從瀏覽器跑一次範例同步

- 打開 `/demo`
- 點 **Sample ticket**
- 點 **Run sync**
- 點 **Replay same request**，看冪等重送的效果

### 4. 或用 curl

```bash
curl -X POST http://127.0.0.1:8000/api/v1/sync/ticket \
  -H "Content-Type: application/json" \
  -d @data/sample_ticket_request.json
```

### 5. 執行測試

```bash
pytest
```

---

## 用 Docker 執行

```bash
docker compose up --build
```

服務：

- API：`http://127.0.0.1:8000`
- n8n：`http://127.0.0.1:5678`

---

## 之後可以改進的地方

- 為送進來的 API 呼叫加上簡單的驗證機制
- 加入真正的佇列或 worker 處理非同步重試
- 提供連接器狀態與工作流程延遲的指標
- 加一個輕量的同步分析儀表板
- 在正式版風格的版本中把 SQLite 換成 PostgreSQL
