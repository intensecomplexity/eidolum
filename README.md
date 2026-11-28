# Eidolum

[![Tests](https://github.com/intensecomplexity/eidolum/actions/workflows/tests.yml/badge.svg)](https://github.com/intensecomplexity/eidolum/actions/workflows/tests.yml) ![Python](https://img.shields.io/badge/Python-3.11-3776AB) ![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688) ![React](https://img.shields.io/badge/React-frontend-61DAFB) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-4169E1)

Who should you actually listen to?

Markets are full of confident predictions, from Wall Street analysts to finance YouTubers and X/StockTwits traders, but there's rarely a real record of who was actually right. Eidolum tracks every prediction, timestamps it so it can't be edited or backdated, and scores it against real market data when its evaluation window expires. Analysts and everyday traders are ranked on the same public leaderboard, judged by the same rules.

![Eidolum homepage — live prediction stats](screenshot-home.png)

![Eidolum leaderboard — The Eidolum 100](screenshot-leaderboard.png)

## Live site

https://www.eidolum.com

577K+ predictions tracked, 5K+ analysts monitored, 463K+ predictions scored (live counts, growing daily).

## Where the data comes from

Licensed financial data APIs: the same class of institutional-grade market data used by trading desks, for both analyst ratings and real-time price verification.

Social predictions: tracked from X/Twitter and StockTwits, held to the same scoring standard as Wall Street.

Tamper-proof timestamps: every prediction is locked the moment it's received. It cannot be edited, backdated, or deleted.

## How scoring works

When a prediction's evaluation window expires, Eidolum looks up the actual price using licensed real-time market data and assigns one of three outcomes: HIT (reached the target within tolerance, score 1.0), NEAR (right direction, missed the target, score 0.5), or MISS (wrong direction or barely moved, score 0.0).

Accuracy = (HITs times 1.0 plus NEARs times 0.5) divided by Total Evaluated, times 100.

Tolerance scales with timeframe (a 1-year call gets more room than a 1-day call) across 7 horizons from 1 day to 1 year.

## The Seven Pillars

Every prediction must satisfy 7 criteria before it counts toward anyone's accuracy score. Vague mentions, macro commentary, and questions are rejected automatically at ingestion.

Rule 1, Specific ticker or sector ETF: a real symbol, not generic "tech stocks" commentary.

Rule 2, Identifiable direction: an explicit rating or price target, or clear directional language.

Rule 3, Specific asset: a single instrument our data providers can price, not a basket or "the market".

Rule 4, Verifiable source identity: an archived source URL, or an immutable tweet ID.

Rule 5, Bounded timeframe: one of 6 fixed evaluation windows, 1 day to 1 year.

Rule 6, Authoritative date: pulled from machine-readable metadata, never a user-supplied or parsed string.

Rule 7, Immutable record: once recorded, it cannot be edited, backdated, or deleted.

This ruleset runs with zero manual review, keeping the public leaderboard trustworthy without a moderation team.

## Features

Leaderboard (the Eidolum 100): top forecasters ranked by accuracy, filterable by sector, source, and prediction volume.

Forecaster profiles: full prediction history, sector breakdown, accuracy over time.

Consensus view: see who's bullish or bearish on any ticker, and who's historically been right.

Top Calls and Activity feed: recently scored predictions and new calls as they come in.

Player accounts: anyone can sign up and submit their own predictions to compete against Wall Street on the same leaderboard.

Gamification: badges, streaks, and seasonal leagues to keep accuracy tracking engaging over time.

LLM-assisted evaluation: a locally-hosted model helps adjudicate ambiguous submissions that fall outside the automated rules.

## Architecture

```mermaid
flowchart LR
    subgraph Sources
        A["Licensed market-data APIs<br/>(analyst ratings, price targets)"]
        B["Social and video<br/>(X, StockTwits, YouTube)"]
        C["RSS and news feeds"]
    end
    subgraph Worker["Background worker (APScheduler, 40+ scheduled jobs)"]
        D["Scrapers and ingestion"]
        E["Validation<br/>(Seven Pillars + LLM-assisted classifier)"]
        F["Evaluator<br/>(price lookup at window expiry)"]
    end
    G[("PostgreSQL<br/>immutable prediction records")]
    H["FastAPI backend"]
    I["React frontend"]
    A --> D
    B --> D
    C --> D
    D --> E --> G
    G --> F
    F -->|"HIT / NEAR / MISS"| G
    G --> H --> I
```

The API server and the worker run as separate services, so deploying the API never restarts the scheduled jobs.

## Tech stack

Frontend: React plus Vite.

Backend: Python 3.11, FastAPI, SQLAlchemy.

Database: PostgreSQL.

Backend hosting: Railway (API and worker as separate services).

Frontend hosting: Vercel.

## Running locally

Backend (needs Python 3.11 and a PostgreSQL database):

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # set DATABASE_URL and the API keys you need
python setup_db.py          # create tables
uvicorn main:app --reload   # API on http://localhost:8000
python worker.py            # scheduled jobs, in a second terminal
```

Frontend:

```bash
cd frontend
npm install
VITE_API_BASE=http://localhost:8000 npm run dev
```

Production deployment is described in [DEPLOYMENT.md](DEPLOYMENT.md).

## Tests

```bash
cd backend
pip install pytest
python -m pytest tests jobs/tests
```

The tests cover scoring, direction and sector rules, classifier validation, leaderboard filters and timestamp anchoring.

## Status

Actively developed and in production since early 2026, built and operated solo end-to-end: architecture, backend, frontend, deployment, and ongoing monitoring.

## Data validation

The Seven Pillars ruleset above runs with zero manual review, which meant designing it with the same discipline as a formal test suite: every rule had to be an unambiguous, automatable pass/fail check before it could be trusted to run unsupervised in production. See [docs/TESTING.md](docs/TESTING.md) for the full validation pipeline, test-style assertions, and edge cases handled.

**Validation pipeline:** Ingestion filtering rejects malformed predictions at the point of entry against all 7 rules. Evaluation-time verification computes HIT/NEAR/MISS outcomes against licensed real-time market data when a prediction's window expires. LLM-assisted edge-case adjudication handles ambiguous submissions that fall outside the deterministic rules, still bound by the same 7 criteria.

## License

Copyright (c) 2026 Nimrod Ryder. All rights reserved. The code is published for reference and review; see [LICENSE](LICENSE).
