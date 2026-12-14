# Health_care_dashboard
# HealthTrack – Patient Symptom Tracker

Patients log symptoms (description + severity 1–10), see them in a table, and view a 30-day average-severity trend chart to share with their doctor.

**Stack:** Python 3.10+, Flask, SQLite (stdlib), vanilla JS front end (no build step, no CDNs), pytest.

## Setup & run
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python run.py            # http://127.0.0.1:5000
pytest                   # run the test suite
```
The SQLite file is created automatically at `instance/healthtrack.db`.

## API
| Method | Path | Purpose |
|---|---|---|
| POST | `/api/symptoms` | Body `{patient_id, description, severity}`. `201` + success message, or `400` with per-field `details`. |
| GET | `/api/patients/<id>/symptoms` | All logs for a patient, **ascending by timestamp**. |
| GET | `/api/patients/<id>/trends` | Daily average severity for the last 30 days (feeds the chart). |

## Layout
```
app/__init__.py    app factory, JSON error handlers
app/db.py          schema + all SQL (parameterised)
app/validation.py  input validation, pure functions
app/routes.py      thin HTTP layer
app/static/        index.html, app.js, style.css
tests/test_api.py  29 tests
```

## Key decisions
- **Server-generated UTC timestamps** in a fixed-width ISO format (microseconds), so string order equals time order and clients can't forge timestamps. `UNIQUE(patient_id, timestamp)` plus a 1µs bump-and-retry guarantees uniqueness even for simultaneous inserts.
- **Validation in two layers:** Python validation returns friendly field errors; SQLite `CHECK` constraints are a backstop. `severity` must be a real integer (`true`, `"5"`, `5.5` are rejected); descriptions are trimmed and capped at 500 chars; `patient_id` is restricted to `[A-Za-z0-9_-]{1,64}`.
- **Security:** parameterised SQL only; front end writes with `textContent` (no XSS from stored text); JSON error responses never leak stack traces.
- **Chart:** hand-built inline SVG, avoiding third-party scripts. Averages are computed in SQL per UTC day.
- **Limitation:** there is no authentication – `patient_id` is trusted. A real product would add auth and per-patient authorization, plus a provider-facing view.

## AI usage
- **Tool:** Claude (Anthropic) generated the initial project scaffold, API, tests, front end and this README.
- **What I verified/changed:** _(fill in honestly – e.g. ran the app and all tests, read every file, tried invalid inputs by hand, changed X.)_
