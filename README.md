# KPayment — Architecture Case Study

> **Confidentiality notice:** No proprietary source code in this repo. Documents infrastructure work done during an 8-week internship at [Kobenzo Wallet](https://kobenzo.co), a French fintech running a live crypto exchange app. Published with supervisor knowledge.

---

## What this is

8-week internship at Kobenzo Wallet (April–June 2026). Three deliverables:

1. **AI module** — built a market prediction microservice with no paid external API dependency
2. **Cloud migration** — migrated the full production stack from a dead AWS setup to Render
3. **Production stabilisation** — containerised the legacy backend, fixed 13 dependency conflicts, set up reproducible local dev

---

## System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  K-Payment Production                   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  [React Native App]  ←──JWT Auth──→  [Rails 6.1 API]   │
│       (TypeScript)                    (Ruby on Rails)   │
│                               │                         │
│                               ↓                         │
│                    [FastAPI AI Service]                  │
│                      (Python 3.x)                       │
│                               │                         │
│                               ↓                         │
│                   [PostgreSQL 15 Database]               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Prediction request flow:**
```
Mobile App → POST /api/v1/predict?symbol=BTC
    → Rails validates JWT
    → Rails proxies to FastAPI
    → FastAPI fetches Binance OHLCV (pandas-ta)
    → FastAPI computes RSI, MACD, Bollinger Bands
    → FastAPI scrapes CoinDesk/CoinTelegraph RSS, scores sentiment
    → Combined signal + confidence score returned to Rails
    → Rails formats + sends to app
    → App displays prediction popup with legal disclaimer
```

---

## AI Module — FastAPI Prediction Microservice

**Constraint:** zero paid external APIs, full data privacy. No OpenAI, no Anthropic, nothing.

**What I built:**

| Component | Implementation |
|---|---|
| Technical indicators | `pandas-ta` — RSI (14), MACD (12/26/9), Bollinger Bands (20) |
| Market data | Binance public API (no auth, no cost) |
| Macro sentiment | RSS scraper — CoinDesk + CoinTelegraph, keyword scoring |
| Signal logic | Weighted score: 60% technical + 40% macro sentiment |
| Output | JSON `{ signal, confidence, disclaimer }` |

- Runs as an independent Render service
- Called via Render internal private network from Rails — AI endpoint not exposed publicly
- Legal disclaimer injected server-side per Kobenzo requirements

---

## Cloud Migration — AWS to Render

**Context:** existing infrastructure was on AWS with expired credentials, decommissioned servers, and lost master keys. Full migration required from scratch.

**Target — Render x3:**

```
┌─────────────────────────────────────────┐
│            Render Dashboard             │
├──────────────┬──────────────┬───────────┤
│  Rails API   │  FastAPI AI  │ PostgreSQL│
│  (Starter)   │  (Starter)   │ (Starter) │
│  $7/month    │  $7/month    │ $7/month  │
└──────────────┴──────────────┴───────────┘
              Total: ~$21/month
```

**Why Render over AWS:**
- Managed buildpacks — no Dockerfile maintenance for production
- PostgreSQL backups with 7-day PITR out of the box
- Environment variables via dashboard (replaces Secrets Manager)
- No cold-start issues at current traffic volume

**Migration steps:**

```bash
# Export from legacy server
pg_dump --format=custom kobenzo > latest.dump   # 88KB

# Create Render PostgreSQL service
# → render.com → New PostgreSQL → Starter → kobenzo-db

# Import
pg_restore --no-acl --no-owner -d $RENDER_DATABASE_URL latest.dump

# Set Rails env vars on Render
DATABASE_URL=<render-internal-url>
SECRET_KEY_BASE=<regenerated>
TWILIO_SID=<value>
SENDGRID_API_KEY=<value>

# Deploy Rails from GitHub → Render auto-detects Ruby buildpack
```

**Local dev stack (Docker):**

```bash
docker-compose up -d

# First run
docker-compose exec backend bash -c \
  "DISABLE_SPRING=1 bundle exec rails db:create db:migrate db:seed"

# Test
curl http://localhost:3000/api/v1/sessions/coins
```

Services: `backend` (Ruby 2.7.8 / Rails 6.1, port 3000) + `db` (PostgreSQL 15, persistent volume)

---

## Production Stabilisation

**React Native dependency conflicts:**

3 private/broken packages. Fixed with `patch-package`:

```bash
npm install --legacy-peer-deps
npx patch-package react-native-aes-crypto
npx patch-package react-native-cloud-fs
# patches committed — fix persists across environments
```

**JWT auth unblocked:**

Discovered the Rails JWT implementation uses `secrets.yml`, not `credentials.yml.enc`. `RAILS_MASTER_KEY` was irrelevant for auth. This unblocked the entire dev environment.

---

## Deliverables Status

| Deliverable | Status |
|---|---|
| AI prediction module (FastAPI) | Done — deployed, tested, validated |
| In-app prediction popup (React Native) | Done — integrated in TradingScreen |
| Docker local dev environment | Done — functional with full migrations |
| Render x3 deployment | In progress (Week 5) |
| PostgreSQL migration | In progress (Week 5) |
| Analysis history table + API | Planned (Week 6) |
| Technical runbook | Planned (Week 7) |
| Full handoff docs | Planned (Week 8) |

---

## Ops Runbook (Excerpt)

```bash
# Restart Rails
# Render Dashboard → kobenzo-rails → Manual Deploy

# Roll back DB
# Render Dashboard → kobenzo-db → Point-in-Time Recovery → pick timestamp

# Rotate a key
# Render Dashboard → kobenzo-rails → Environment → update → redeploy

# Live logs
# Render Dashboard → kobenzo-rails → Logs
```

---

## Stack

```
Frontend      React Native (TypeScript) — Android/iOS
Backend API   Ruby on Rails 6.1 — REST, JWT auth
AI Service    FastAPI (Python) — async, self-contained prediction service
Database      PostgreSQL 15 — Render managed, PITR backups
DevOps        Docker (local) · Render (production) · GitHub (CI/CD)
Security      JWT · env vars · Render internal network
```

---

*Internship: April–June 2026 · Kobenzo Wallet · Supervised by Landry Touba-Kobenzo*
*No proprietary code included. Architecture details shared with supervisor knowledge.*
