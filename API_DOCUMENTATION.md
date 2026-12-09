# API Documentation — Chirogexv

## 1. API Overview and Base URLs

- **Server:** FastAPI + Uvicorn (`python/gui_server.py`)
- **Base URL (Local):** `http://localhost:8000`
- **Validation:** Pydantic v2 (`pydantic>=2.0.0`)
- **Authentication:** None (local-only desktop API)

## 2. REST Endpoints (`python/gui_server.py`)

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Health check endpoint |
| `GET` | `/settings` | Retrieve current settings from `chirogexv_settings.json` |
| `POST` | `/settings` | Update and persist settings |
| `GET` | `/gestures` | List custom gestures from `chirogexv_custom_gestures.json` |
| `POST` | `/gestures` | Add or update a custom gesture |
| `DELETE` | `/gestures/{name}` | Delete a custom gesture by `name` |
| `GET` | `/api/system-status` | Retrieve active status of gesture and voice engines |
| `GET` | `/api/all-gestures` | Retrieve built-in and custom gestures |
| `GET` | `/api/voice-commands` | Retrieve available voice command mappings |
| `POST` | `/api/engines/start` | Start gesture/voice engines after frontend permission |

## 3. WebSocket Endpoints

| Protocol | Path | Purpose |
|---|---|---|
| `WS` | `/trainer/stream` | Real-time gesture trainer landmark/frame stream |
| `WS` | `/voice/stream` | Real-time voice engine status and recognition stream |

## 4. Request & Response Examples

### `GET /settings`

```json
{
  "camera_index": 0,
  "cursor_smoothing": 5,
  "click_threshold_px": 30,
  "drag_hold_time_sec": 0.6,
  "double_click_time_sec": 0.35,
  "cooldown_period_sec": 0.3,
  "voice_commands_enabled": true,
  "gesture_trainer_enabled": true,
  "wakeword": "GD"
}
```

### Error Responses

- `422 Unprocessable Entity` — Returned automatically by FastAPI/Pydantic when request body validation fails.
- `404 Not Found` — Returned when targeting a non-existent gesture in `DELETE /gestures/{name}`.

## 5. Testing

- `tests/test_api.py` covers API endpoint behavior (requires `requirements.txt` installed).
- `Frontend/src/__tests__/api.test.js` tests frontend URL generation and settings JSON parsing (`npm test` passes).

---

*Related: [ARCHITECTURE.md](ARCHITECTURE.md) · [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) · [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md)*
