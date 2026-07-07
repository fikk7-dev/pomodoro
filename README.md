# FikM Pomodoro

A full-stack Pomodoro productivity app built with Flask. Users track tasks, run focus/break timers, earn coins per completed focus session, and spend those coins on visual themes in the Theme Shop that change the entire app's color scheme live.

## Stack

- **Backend:** Flask, Flask-SQLAlchemy, Flask-Login, Flask-Migrate
- **Database:** SQLite (swap `DATABASE_URL` for Postgres/MySQL in production — the code is DB-agnostic)
- **Frontend:** Tailwind CDN + vanilla CSS (`app/static/css/theme.css`, `app/static/css/app.css`) + vanilla JS (no framework)
- **Icons:** Font Awesome 6 (CDN)

## Architecture

The app follows a layered, modular structure so each concern is isolated and independently testable:

```
app/
  models/       SQLAlchemy models (User, Task, Theme, UserTheme, CoinTransaction, PomodoroSession)
  services/     Business logic — the ONLY layer that touches models/db directly for writes
  routes/       Thin Flask blueprints — parse request, call a service, return response
  static/       CSS + JS, no build step required
  templates/    Jinja2 templates, theme-aware via CSS custom properties
```

**Why services exist:** routes never contain business rules. `theme_service.purchase_theme()` is the single place that checks ownership, debits coins, and records the purchase — whether it's called from the shop route, a future admin tool, or a test, the invariants can't be bypassed.

### Data model

| Model | Purpose |
|---|---|
| `User` | FikM Account: credentials, coin balance, equipped theme |
| `Task` | To-do items, linked to pomodoro sessions, tracks estimated vs completed pomodoros |
| `Theme` | Shop catalog item — price + a set of CSS custom-property colors |
| `UserTheme` | Ownership join table (unique per user+theme, prevents double-purchase) |
| `CoinTransaction` | Append-only ledger — every coin change (earn or spend) is recorded with a reason, so balances are always auditable/reconstructable |
| `PomodoroSession` | A completed focus/break interval; focus sessions ≥5 min earn coins (2 coins/min, capped at 120 min) |

### Coin economy logic (`services/coin_service.py`, `services/pomodoro_service.py`)

- Coins are only ever mutated through `credit_coins()` / `debit_coins()` — both write a `CoinTransaction` row alongside the balance change, so nothing silently changes `user.coins`.
- `debit_coins()` raises `InsufficientCoinsError` if the balance would go negative — enforced server-side, never trusted from the client.
- Focus session reward: `2 coins × duration_minutes`, minimum 5 minutes to qualify, capped at 120 rewardable minutes per session (prevents gaming via absurd durations).

### Theme system (`services/theme_service.py`)

- Themes ship as rows in the `themes` table (seeded via `flask seed-themes`), not hardcoded CSS files — an admin could add a new theme via the DB with zero deploys.
- Each theme defines 7 CSS custom properties (`--theme-bg`, `--theme-primary`, etc.). The active theme's variables are injected inline in `base.html` on page load, and applied live via JS (`theme.js`) when equipping without a full reload.
- `purchase_theme()` and `equip_theme()` both re-verify ownership server-side — the shop UI is just a convenience layer, not a trust boundary.

## Setup

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env          # edit SECRET_KEY at minimum

export FLASK_APP=run.py       # Windows: set FLASK_APP=run.py
flask init-db
flask seed-themes

flask run
```

Visit `http://127.0.0.1:5000`, register a FikM Account, and start a focus session.

## CLI commands

| Command | Effect |
|---|---|
| `flask init-db` | Creates all tables (idempotent, won't drop existing data) |
| `flask seed-themes` | Inserts the 6 default shop themes if not already present |
| `flask reset-db` | **Destructive.** Drops and recreates all tables (asks for confirmation) |

## Extending

- **New theme:** add a row via `app/cli.py`'s `DEFAULT_THEMES` list (or directly in DB) with the 7 `css_*` color fields, a `price`, and re-run `flask seed-themes`.
- **New coin-earning action:** call `coin_service.credit_coins(user, amount, reason="...")` from the relevant service — never set `user.coins` directly.
- **Production DB:** set `DATABASE_URL` to a Postgres/MySQL connection string; no code changes needed since SQLAlchemy abstracts the dialect.
- **Production server:** run behind Gunicorn/uWSGI (`gunicorn run:app`), not `flask run`.
