# fitness_by_ferenc

A Whoop-style daily dashboard for a Garmin Epix Gen2, self-hosted on a home
server - no Garmin Connect+ subscription, no LLM calls, everything computed
by plain, documented formulas.

## What it does

- Pulls HR, HRV, sleep, and steps from Garmin Connect (unofficial API).
- Computes, every 10 minutes:
  - **Strain** (1-100) - Edwards TRIMP from intraday heart rate, log-scaled
    against your own trailing training load.
  - **Sleep score** (1-100) - Garmin's own score when available, else a
    duration/stages fallback.
  - **Recovery** (1-100) - HRV and resting HR against your previous 14 nights,
    plus sleep, with weights fitted to WHOOP's recovery score (see
    `analysis/`). The Health Monitor judges resting HR, respiration and
    blood oxygen against the same 14 nights; HRV uses Garmin's own range.
  - A **daily effort level** (0 = rest, 10 = all out) derived from
    readiness and yesterday's strain - how hard to go, whatever the sport.
- Serves a small dashboard (4 rings + recommendation) and a JSON API.
- Ships an iOS Scriptable widget that reads the JSON API over Tailscale, so
  you get the numbers on your Home Screen without opening any app.

## Layout

| File | Purpose |
|---|---|
| `garmin_client.py` | Garmin Connect login/session caching + raw data fetch |
| `scoring.py` | All the rule-based math (strain, sleep, readiness, recommendation) |
| `storage.py` | SQLite persistence |
| `sync.py` | Scheduled job: fetch -> score -> save |
| `backup.py` | Scheduled job: daily SQLite backup + retention pruning |
| `app.py` + `templates/dashboard.html` | Flask dashboard + `/api/today` |
| `systemd/` | Unit files to run `sync.py`/`backup.py` on a timer and `app.py` as a service |
| `widget/GarminWidget.js` | iOS Scriptable home-screen widget |
| `tests/test_scoring.py` | Unit tests for the scoring math (`pytest`, see `requirements-dev.txt`) |
| `analysis/` | Offline WHOOP-vs-Garmin comparison used to sanity-check the formulas (`requirements-analysis.txt`; reads and writes the gitignored `data/`) |
| `docs/SETUP.md` | Full deployment walkthrough for the Linux Mint server + Tailscale + iOS |

See `docs/SETUP.md` for the actual deploy steps.

## Explicitly not in v1

No chat interface and no LLM calls anywhere - scores and recommendations
are deterministic and free to run. That can be layered on later without
touching this scoring core.
