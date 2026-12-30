# Debug Changelog & Regression Ledger

This ledger tracks resolved bugs, verified root causes, modified files, and architectural invariants so past regressions are never reintroduced.

---

## 2026-12-30 — Django Admin `/admin/boards/customuser/` `AttributeError` on Python 3.14

- **Symptom:** Visiting `/admin/boards/customuser/` (Django admin changelist) raised:
  `AttributeError: 'super' object has no attribute 'dicts' and no __dict__ for setting new attributes`
  at `django/template/context.py`, line 41 (`BaseContext.__copy__`), triggered during `{% change_list_object_tools %}` in `admin/change_list.html`.
- **Root Cause:** `workboard/venv` runs Python 3.14.5 with `Django==5.1.1`. Django 5.1.1 predates Python 3.14 and implements `BaseContext.__copy__` via `duplicate = copy(super()); duplicate.dicts = self.dicts[:]`. In Python 3.14, `copy(super())` returns a `super` proxy object rather than a shallow copy of the instance, causing attribute assignment on `duplicate` to fail.
- **Fix Applied:**
  - Upgraded `Django` in `workboard/venv` from `5.1.1` to `5.2.20` (Django 5.2 LTS, which supports Python 3.14).
  - Updated `Django==5.1.1` -> `Django==5.2.20` in `workboard/requirements.txt`.
- **Invariants Established:**
  - When running `workboard` on Python 3.14+, `Django` must remain at `>=5.2.8` (currently pinned at `5.2.20` LTS) so `BaseContext.__copy__` and other template/context internals remain compatible with Python 3.14.

---

## 2026-12-30 — GitHub Pages URL `https://abhishek6827.github.io/kanban_workboard` Returning 404

- **Symptom:** Opening `https://abhishek6827.github.io/kanban_workboard` (and the link sent in Telegram deploy alerts) returns `404 Not Found` from GitHub Pages.
- **Root Cause:**
  1. GitHub Pages project URLs are case-sensitive and match the repository name `Abhishek6827/Kanban_WorkBoard` (`https://abhishek6827.github.io/Kanban_WorkBoard/`).
  2. `workboards/package.json` (`homepage`) and `.github/workflows/deploy.yml` (Telegram alert link) hardcoded lowercase `/kanban_workboard`, and `deploy.yml` used Telegram `parse_mode: "Markdown"`, which stripped `_` into `kanbanworkboard`.
- **Fix Applied:**
  - Updated `homepage` in `workboards/package.json` to `https://abhishek6827.github.io/Kanban_WorkBoard`.
  - Updated `.github/workflows/deploy.yml` to use `steps.deployment.outputs.page_url || 'https://abhishek6827.github.io/Kanban_WorkBoard/'` with `parse_mode: "HTML"`.
- **Invariants Established:**
  - Always use the exact repository casing `/Kanban_WorkBoard/` in GitHub Pages URLs (`vite.config.js` `base`, `package.json` `homepage`, and CI notifications), and never send unescaped `_` URLs via Telegram legacy `Markdown` mode.
