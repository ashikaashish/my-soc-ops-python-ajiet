# Copilot Workspace Instructions

## Quick Start

1. **Verify dependencies**: Python 3.13+, `uv` installed
2. **Sync packages**: `uv sync`
3. **Run tests**: `uv run pytest` (25 tests, must all pass)
4. **Start server**: `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
5. **Open browser**: Use `$BROWSER http://localhost:8000` (NOT VS Code Simple Browser)

## Project Overview

**Soc Ops** is an interactive Social Bingo game for in-person mixers. Players find people who match questions displayed on a 5x5 bingo board, mark qualifying squares, and win by getting 5 in a row (horizontally, vertically, or diagonally).

Built with **Python 3.13**, **FastAPI**, **Jinja2** templates, **HTMX**, and **Pydantic** models.

## Development Checklist

Before committing changes, ensure:
- ✅ `uv run ruff check .` passes with no errors (Python 3.13 target, line-length 88)
- ✅ `uv run pytest` passes (all 25 tests)
- ✅ Code follows conventions: snake_case, type hints, no unused imports
- ✅ Docstrings for public functions/classes
- ✅ No use of VS Code Simple Browser

## Architecture

```
app/
├── main.py              # FastAPI app, routes, HTMX endpoints
├── models.py            # Pydantic models (GameState, BingoSquareData, BingoLine)
├── game_service.py      # GameSession dataclass, state management
├── game_logic.py        # Core logic (board generation, bingo detection)
├── data.py              # Question bank
├── templates/           # Jinja2 templates (HTMX-powered)
│   ├── base.html        # Base layout
│   ├── home.html        # Entry point
│   └── components/      # Reusable components
│       ├── bingo_board.html
│       ├── bingo_modal.html
### Models (Pydantic)

# SOC Ops Workspace Instructions

## 🚦 Mandatory Development Checklist

- [ ] Lint: `uv run ruff check .`
- [ ] Build/Run: `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
- [ ] Test: `uv run pytest`

---

**Soc Ops** is a FastAPI+HTMX social bingo game for in-person mixers. Mark people who match questions on a 5x5 board—win with 5 in a row.

**Stack:** Python 3.13, FastAPI, Jinja2, HTMX, Pydantic

**Key files:**
- `app/main.py` – FastAPI app/routes
- `app/models.py` – Pydantic models
- `app/game_service.py` – GameSession state
- `app/game_logic.py` – Board logic
- `app/data.py` – Question bank
- `app/templates/` – Jinja2/HTMX UI
- `app/static/css/app.css` – CSS utilities
- `tests/` – API & logic tests

**Conventions:**
- Type hints required
- snake_case for functions/vars, PascalCase for classes
- Imports: stdlib, 3rd-party, local
- Use `ConfigDict(frozen=True)` for immutable Pydantic models

**State:**
- GameSession holds board, state, winning line (server-side, cookie session)
- Free space always at center (id 12)

**Styling:**
- Use only utility classes from `app/static/css/app.css`
- No inline styles; use CSS variables for theme

**Frontend:**
- See `frontend-design.instructions.md` for creative UI rules

**Agents:**
- See `.github/agents/` for TDD, quiz-master, ui-review, pixel-jam

**Ruff:**
```toml
target-version = "py313"
line-length = 88
select = ["E", "F", "I", "N", "W"]
```

**Important:**
- No VS Code Simple Browser—use `$BROWSER` for preview
- All tests must pass before commit
- Use utility CSS only

**Docs:**
- [Workshop guides](../../workshop/)
- [CONTRIBUTING.md](../../CONTRIBUTING.md)

---

