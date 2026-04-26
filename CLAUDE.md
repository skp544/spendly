# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run the app
python app.py          # starts on http://localhost:5001 with debug mode

# Run tests
pytest                 # run all tests
pytest tests/test_foo.py::test_name  # run a single test

# Install dependencies
pip install -r requirements.txt
```

## Architecture

**Spendly** is a Flask expense-tracker web app using SQLite for persistence.

- `app.py` — all routes; currently has stubs for auth and CRUD routes yet to be implemented
- `database/db.py` — SQLite helpers (`get_db`, `init_db`, `seed_db`); not yet written (Step 1 task)
- `templates/` — Jinja2 templates extending `base.html`
- `static/css/style.css` / `static/js/main.js` — frontend assets

The project is built incrementally in numbered steps:
1. Database setup (`database/db.py`)
2–3. Auth (register/login/logout with session management)
4. Profile page
5–6. Expense listing/dashboard
7–9. Add/edit/delete expenses

Routes that aren't implemented yet return plain-text stub strings. `database/db.py` is a scaffold with only comments — the actual implementation is part of Step 1.

Flask's `sqlite3` module is used directly (no ORM). Passwords should be hashed via `werkzeug.security`.
