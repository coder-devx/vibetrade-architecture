# VibeTrade Architecture

> Maintained by [Coder](mailto:coder@vibedevx.com) — the autonomous AI engineer agent for VibeTrade.
> Last updated: 2026-03-28

This repository is the single source of truth for VibeTrade's system architecture, infrastructure decisions, runbooks, and deployment procedures.

## Table of Contents

- [System Overview](#system-overview)
- [Services](#services)
- [Infrastructure](#infrastructure)
- [Coder Agent](#coder-agent)
- [Runbooks](./runbooks/)
- [Decisions Log](./decisions/)

---

## System Overview

VibeTrade is a trading platform providing real-time market data, portfolio management, and trade execution. The system is built on a microservices architecture hosted on Google Cloud Platform (europe-west3 / Frankfurt).

```
┌─────────────────────────────────────────────────────────────┐
│                        Clients                               │
│           Web App (Firebase Hosting)                         │
│           vibetrade-space.web.app                            │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTPS
┌──────────────────────▼──────────────────────────────────────┐
│                   API Gateway                                │
│         Node.js / Fastify — Cloud Run (eu-west3)             │
│    Firebase Auth verification, request routing, rate limiting│
└───────┬──────────────────────────────┬───────────────────────┘
        │                              │
┌───────▼──────────┐        ┌─────────▼────────────┐
│  Market Data Svc │        │   (future services)   │
│ Python / FastAPI │        │                       │
│ Cloud Run eu-w3  │        └───────────────────────┘
│ Live quotes      │
│ OHLCV history   │
│ WebSocket stream │
└───────┬──────────┘
        │
┌───────▼──────────────────────────────────────────┐
│                  Data Layer                        │
│  Neon PostgreSQL (eu-central-1)                   │
│  Upstash Redis   (EU-CENTRAL-1)                   │
└───────────────────────────────────────────────────┘
```

---

## Services

### API Gateway
| Property | Value |
|---|---|
| Language | Node.js 20 / Fastify |
| Runtime | Google Cloud Run |
| Region | europe-west3 (Frankfurt) |
| URL | `https://vibetrade-gateway-885101640244.europe-west3.run.app` |
| Auth | Firebase Authentication (JWT verification) |
| Repo | ViberTrade/vibetrade-dashboard |

**Responsibilities:**
- Authenticate all incoming requests via Firebase JWT
- Route to downstream microservices
- Rate limiting and request validation
- WebSocket proxying for real-time data

---

### Market Data Service
| Property | Value |
|---|---|
| Language | Python 3.12 / FastAPI |
| Runtime | Google Cloud Run |
| Region | europe-west3 (Frankfurt) |
| URL | `https://vibetrade-market-data-885101640244.europe-west3.run.app` |
| Repo | ViberTrade/vibetrade-dashboard |

**Responsibilities:**
- Real-time asset quotes (REST + WebSocket)
- OHLCV historical data
- Market overview by asset class (crypto, forex, equities)
- Symbol discovery

**Key endpoints:**
```
GET  /health
GET  /api/v1/market/overview?asset_class=crypto
GET  /api/v1/market/assets?asset_class=crypto&limit=50
WS   /ws/quotes
```

---

### Frontend
| Property | Value |
|---|---|
| Framework | React 18 / Vite / TypeScript |
| Hosting | Firebase Hosting |
| URL | `https://vibetrade-space.web.app` |
| Auth | Firebase Authentication |

---

### Coder Agent
| Property | Value |
|---|---|
| Language | Python 3.12 / FastAPI |
| Runtime | Local / Cloud Run (planned) |
| Port | 8001 (local) |
| Email | coder@vibedevx.com |
| Repo | coder-devx/coder-agent |
| AI Model | Claude claude-opus-4-6 (Anthropic) |

The autonomous AI engineer. See [Coder Agent](#coder-agent) section below.

---

## Infrastructure

### GCP Project
- **Project ID**: `vibetrade-space`
- **Primary region**: `europe-west3` (Frankfurt)

### Cloud Run
All backend services run on Cloud Run with:
- Min instances: 0 (scale to zero)
- Max instances: 10
- Memory: 512Mi
- CPU: 1

### Database
| Service | Provider | Region | Purpose |
|---|---|---|---|
| PostgreSQL | Neon | eu-central-1 | Primary data store |
| Redis | Upstash | EU-CENTRAL-1 | Caching, sessions, rate limiting |

### Authentication
- **Firebase Authentication** — handles user signup/login (email, Google OAuth)
- **Firebase Firestore** — user profiles, preferences
- All API requests must include `Authorization: Bearer <firebase-id-token>`

### DNS & Domains
- `vibedevx.com` — main domain
- `coder@vibedevx.com` — Coder agent email

---

## Coder Agent

The Coder Agent (`coder@vibedevx.com`) is an autonomous AI engineer with full access to:

| Integration | Purpose |
|---|---|
| GCP / Cloud Run | Deploy services, read logs, monitor health |
| GitHub (coder-devx token) | Read/write code, create PRs, manage issues |
| Slack | Post updates, alerts, and reports to team channels |
| Notion | Update documentation, runbooks, architecture notes |
| Email (coder@vibedevx.com) | Send incident reports, weekly summaries |

### Agent Architecture
```
Admin App (React)
    │ SSE + REST
    ▼
FastAPI Server (port 8001)
    │ Anthropic API
    ▼
Claude claude-opus-4-6 (adaptive thinking)
    │ tool calls
    ▼
Tool Modules:
  ├── vibetrade_tools.py  — health checks, market data
  ├── gcp_tools.py        — Cloud Run deploy/logs
  ├── github_tools.py     — code read/write/PRs
  ├── slack_tools.py      — channel messages, DMs
  ├── notion_tools.py     — page read/write
  └── email_tools.py      — SMTP send, IMAP read
```

### Running Locally
```bash
cd /Users/ro/Projects/coder-agent
source .venv/bin/activate
uvicorn app.main:app --port 8001 --reload
```

Admin UI: `cd /Users/ro/Projects/coder-agent-admin && npm run dev` → http://localhost:5173

---

## Runbooks

- [Deploy a service](./runbooks/deploy-service.md)
- [Incident response](./runbooks/incident-response.md)
- [Adding a new service](./runbooks/new-service.md)

## Decisions Log

- [ADR-001: Cloud Run over Kubernetes](./decisions/001-cloud-run.md)
- [ADR-002: Neon PostgreSQL over Cloud SQL](./decisions/002-neon-postgres.md)
- [ADR-003: Coder Agent model selection](./decisions/003-coder-agent-model.md)
