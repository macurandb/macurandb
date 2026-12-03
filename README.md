# Duany Baró Menéndez

**AI Engineer — LLM agents with Claude, evals & cost-efficient pipelines**

Software engineer with 15+ years building production systems, mostly in Python and Go.
I work on the architecture side as much as the code: service boundaries, data pipelines, cloud infrastructure.
Lately most of that work is LLM agents built on Claude, where the model only does what code can't and everything else stays deterministic and tested.

## Selected work

- **[sessioncoach](https://github.com/macurandb/sessioncoach)** — Local CLI and dashboard that measures what Claude Code really costs from its transcripts, warns before a cold prompt-cache rewrite and backtests its figures against Claude Code's own cost counter. Python standard library only. [MÉTRICA: ahorro medido en tus propias sesiones]
- **upwork-scout** (private) — Job-offer evaluator where scoring is deterministic Python over a YAML rubric pinned by golden tests; the LLM only extracts fields and drafts text, and every output is validated with pydantic before it is persisted. SQLite state with rubric and prompt hashes on each verdict.
- **DAF Smart Solutions platform** (private) — Agentic platform in Rust (Axum + SQLx), a Go governance and identity service on Postgres, and a versioned NATS event-schema registry shared across services.
- **[ai-agents-cookbook](https://github.com/macurandb/ai-agents-cookbook)** — Python agent patterns: ReAct, tool use, multi-agent routing, RAG and generator/reviewer loops.

## Stack

Python · Go · SQL (PostgreSQL, SQLite, BigQuery) · Claude API & Claude Code · pydantic · pytest · FastAPI · AWS · GCP · Docker · Kubernetes · Terraform · GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/duany-baro-menendez/) · Montevideo, Uruguay · Open to remote roles
