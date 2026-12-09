# Contributing Guidelines — Chirogexv

## 1. Prerequisites
- Python 3.10+ (`pip install -r requirements.txt`)
- Node.js 18+ (`cd Frontend && npm install`)

## 2. Development Workflow
1. Fork or branch from `main`.
2. Run the backend and frontend locally via `.\run_chirogexv.ps1` (Windows) or manually:
   - Backend: `python python/main.py --all`
   - Frontend: `cd Frontend && npm run dev`
3. Run tests before submitting a Pull Request:
   - Frontend: `cd Frontend && npm test`
   - Frontend Lint: `cd Frontend && npm run lint`
   - Python: `python -m pytest -q`

## 3. Coding Standards
- Follow existing Python and React 19 / ES Module conventions.
- Keep documentation (`README.md`, `API_DOCUMENTATION.md`, `DATABASE_SCHEMA.md`) in sync with code changes.

---

*Related: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) · [TASK.md](TASK.md) · [README.md](README.md)*
