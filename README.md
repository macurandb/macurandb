# Duany Baró Menéndez

**AI Engineer — LLM agents with Claude, evals & cost-efficient pipelines**

Software engineer with 15+ years building production systems, mostly in Python and Go.
I work on the architecture side as much as the code: service boundaries, data pipelines, cloud infrastructure.
Lately most of that work is LLM agents built on Claude, where the model only does what code can't and everything else stays deterministic and tested.

## Selected work

- **[sessioncoach](https://github.com/macurandb/sessioncoach)** — Local CLI and dashboard that measures what Claude Code really costs from its transcripts, warns before a cold prompt-cache rewrite and backtests its figures against Claude Code's own cost counter. Python standard library only. [MÉTRICA: ahorro medido en tus propias sesiones]
- **daf-forge** (private) — Platform for building and running LLM agents, in Rust with a split control plane and data plane. Includes an evaluation layer (golden sets, LLM-as-judge, RAG and safety metrics) that gates an agent before it is promoted, OIDC claim mapping and encrypted per-tenant secrets.
- **daf-meta-hub** (private) — Messaging gateway in Go (WhatsApp, Instagram, Messenger, email) with hexagonal architecture. Webhook delivery with exponential-backoff retries, a per-URL circuit breaker and stored attempts for replay; idempotency keys, Redis rate limiting, JWT verification and AES-encrypted credentials.
- **upwork-scout** (private) — Job-offer evaluator where scoring is deterministic Python over a YAML rubric pinned by golden tests; the LLM only extracts fields and drafts text, and every output is validated with pydantic before it is persisted.
- **campaignguard** (private) — Ad-operations tool built around guardrails: dry run first, everything created paused, no deletes, a spend cap and an audit log for every change. It also reconciles the leads an ad produces against the ones that reach their destination.

## Stack

Python · Go · Rust · SQL (PostgreSQL, SQLite, BigQuery) · Claude API & Claude Code · pydantic · pytest · FastAPI · Redis · AWS · GCP · Docker · Kubernetes · Terraform · GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/duany-baro-menendez/) · Montevideo, Uruguay · Open to remote roles
