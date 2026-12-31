### Hi, I'm Meraj Mahir Haque

Backend & full-stack developer based in Dhaka, Bangladesh. I focus on transactional APIs, fault-tolerant background systems, and practical software backed by automated testing and CI.

#### Featured Projects

| Project | What It Does | Key Engineering | Stack |
| :--- | :--- | :--- | :--- |
| **[`baki-ledger`](https://github.com/Meraj-Mahir-Haque/baki-ledger)** | Multi-tenant inventory & customer credit-ledger (*Baki Khata*) web app for small retail shops | `shop_id` JWT isolation (Argon2 + HS256), append-only ledger math, optimistic locking (`409 Conflict`), Zod-validated Banglish AI draft parsing, `pytest` concurrency tests, CI | Next.js, TypeScript, FastAPI, PostgreSQL, Docker |
| **[`barta-relay`](https://github.com/Meraj-Mahir-Haque/barta-relay)** | Multi-channel notification & OTP dispatcher API built as the reliability companion to `baki-ledger` | `FOR UPDATE SKIP LOCKED` priority workers, Redis Lua rate/SMS caps, `gobreaker/v2` failover, HMAC-SHA256 webhooks, chaos server (`cmd/mock-sms`), embedded Ops Console, CI | Go, PostgreSQL, Redis, Docker, HTML/CSS/JS |
| **[`ShebaGrid`](https://github.com/Asifkamal05/ShebaGrid)** *(team project)* | Urban complaint & pothole triage platform for DNCC and DSCC | CSV/PDF ward report export utility and Brevo email notifications (15 commits, #2 contributor) | TypeScript, PLpgSQL, CSS |

#### Core Stack

- **Languages:** Go, Python, TypeScript, SQL
- **Backend & Data:** FastAPI, chi, PostgreSQL, Redis, SQLAlchemy / Alembic, pgx
- **Frontend:** Next.js, React, Tailwind CSS
- **Tooling:** Docker Compose, GitHub Actions, pytest, Go `-race` testing, Prometheus metrics

#### Connect

- **LinkedIn:** [linkedin.com/in/YOUR-HANDLE](https://www.linkedin.com/in/YOUR-HANDLE)
- **Email:** your.email@example.com
