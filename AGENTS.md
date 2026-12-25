# AGENTS.md

給維護這個專案的人與 AI 編碼工具看的說明。對外介紹寫在 `README.md`。

這是公開 repo，本檔也看得到：不要寫金鑰、token、個人資料或本機路徑。

## 專案概要

FastAPI 商業資料同步／流程編排 demo：接收客服單或潛在客戶資料，驗證後用 AI 服務補充資訊（失敗會換備援），觸發 n8n 或 webhook，再送到下游連接器，並在 SQLite 保存執行紀錄。定位是資料同步服務，不是聊天機器人。

## 檔案

| 路徑 | 用途 |
| --- | --- |
| `app/main.py` | 應用程式入口 |
| `app/api/` | 路由：demo、健康檢查、同步 |
| `app/core/config.py` | 所有設定（環境變數） |
| `app/services/sync_service.py` | 同步流程主幹 |
| `app/services/provider_router.py` | AI 服務選擇與備援順序 |
| `app/providers/` | OpenAI、Anthropic、Gemini、Mock |
| `app/connectors/` | Slack、GitHub、Sheets、自訂 webhook |
| `app/db/repository.py` | SQLite 執行紀錄 |
| `app/static/demo/` | 前端操作台，純靜態檔，沒有建置步驟 |
| `workflows/` | n8n 流程檔與範例資料 |

## 指令

套件裝在虛擬環境；CI 用 Python 3.11。

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload      # 操作台在 http://127.0.0.1:8000/demo/
python -m pytest -q                # 測試，CI 在每次 push 與 PR 也會跑
docker compose up --build          # API 加 n8n，需要先有 .env
```

`.env` 從 `.env.example` 複製，不進 git。預設用 `mock`，不需要任何 API 金鑰。

## 修改時注意

- 相同的 `idempotency_key` 若先前已成功，要回傳已存的結果，不能重複送到下游；改同步流程後要跑 `tests/test_idempotency.py`。
- 新增 AI 服務：在 `app/providers/` 實作 `BaseProvider`，並登記到 `provider_router.py`；備援順序由 `PROVIDER_FALLBACK_ORDER` 決定。
- 沒設定 `N8N_WEBHOOK_URL` 時，工作流程階段要略過而不是報錯。
- 連接器預設全部關閉，測試不能真的呼叫外部服務。
- `workflows/n8n_ticket_triage_workflow.json` 改完要實際匯入 n8n 跑一次；只看 JSON 看不出網址或欄位在匯入後改變。
- `README.md` 與 `README.en.md` 內容要一起改。
