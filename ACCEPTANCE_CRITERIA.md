# Acceptance Criteria — Chirogexv

## 1. Feature: Backend Startup & Standby Mode
- **Preconditions:** Python 3.10+ and `requirements.txt` installed.
- **Expected Behaviour:** `python python/main.py --all` starts FastAPI on port `8000` in standby mode without activating camera/microphone until `POST /api/engines/start` is called.
- **Verification Status:** Implemented in `python/main.py`; runtime requires full Python dependencies.

## 2. Feature: Settings Persistence (`/settings`)
- **Preconditions:** FastAPI server running on `http://localhost:8000`.
- **Positive Scenario:** `GET /settings` returns valid JSON matching `chirogexv_settings.json`; `POST /settings` with valid Pydantic fields persists updates.
- **Negative Scenario:** `POST /settings` with invalid field types returns `422 Unprocessable Entity`.
- **Verification Status:** Frontend parsing tested in `Frontend/src/__tests__/api.test.js` (`npm test` passes).

## 3. Feature: Custom Gesture Management (`/gestures`)
- **Positive Scenario:** `POST /gestures` adds a gesture to `chirogexv_custom_gestures.json`; `DELETE /gestures/{name}` removes it.
- **Negative Scenario:** `DELETE /gestures/{name}` for a non-existent name returns `404 Not Found`.
- **Verification Status:** Implemented in `python/gui_server.py`; `tests/test_api.py` covers API endpoints.

## 4. Feature: Frontend Routing & Metadata Integrity
- **Positive Scenario:** `Frontend/src/__tests__/metadata.test.js` validates built-in gesture structure, unique gesture names, and available actions list.
- **Verification Status:** **Verified passing** (`cd Frontend && npm test` — 6/6 tests pass).

---

*Related: [PRD.md](PRD.md) · [API_DOCUMENTATION.md](API_DOCUMENTATION.md) · [TASK.md](TASK.md)*
