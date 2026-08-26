# MiMSMS Dashboard Fix v2

Replace these files in your existing project:

- `backend/tasks.py`
- `backend/main.py`
- `frontend/src/App.jsx`

## What this patch fixes

### 1. Correct campaign status

Old behavior:

- 2 recipients
- 0 delivered
- 2 failed
- campaign status = `COMPLETED`

New behavior:

- all failed -> `FAILED`
- all delivered -> `COMPLETED`
- mixture of delivered and failed -> `COMPLETED_WITH_ERRORS`
- DLR/submission still outstanding -> `PROCESSING`

### 2. CSV/TXT import

The frontend now:

- extracts Bangladesh numbers from arbitrary CSV/TXT text
- recognizes:
  - `017XXXXXXXX`
  - `+88017XXXXXXXX`
  - `88017XXXXXXXX`
- normalizes them to `8801XXXXXXXXX`
- removes duplicates
- places the normalized numbers into the recipients field
- shows the first 10 recipients in a preview

### 3. MiMSMS balance errors

The backend now returns normalized balance data:

```json
{
  "ok": true,
  "balance": "...",
  "expiry": "...",
  "error": null
}
```

If MiMSMS rejects the request, the frontend will show the real provider error instead of
`See API response`.

### 4. Provider failure reason

Click a campaign name. The recipient detail table now includes `Provider response`,
so authentication / IP whitelist / Sender ID / validation failures are visible.

## Restart after replacing files

Stop FastAPI and Celery with Ctrl+C, then:

Terminal 1:

```powershell
cd backend
.venv\Scripts\Activate.ps1
uvicorn main:app --reload
```

Terminal 2:

```powershell
cd backend
.venv\Scripts\Activate.ps1
celery -A celery_app.celery worker --loglevel=INFO --pool=solo
```

Vite normally hot reloads `App.jsx`. If not:

```powershell
cd frontend
npm run dev
```

## Debug the balance directly

Open:

`http://127.0.0.1:8000/api/balance`

A successful response should include `ok: true` and a non-null `balance`.

If `ok` is false, inspect `error`, `provider_status_code`, and `raw`.
