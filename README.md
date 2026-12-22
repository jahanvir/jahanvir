## Jahanvi Raycha

Backend and integration engineer. I connect systems that were never designed to talk
to each other — CRM, accounting, booking and payment APIs — and keep them working at
multi-tenant scale.

Six years, most of it remote contract work for SaaS companies and agencies in Sweden
and the US. Python, Node.js, PostgreSQL, Docker, AWS.

Open to remote integration, backend and solutions engineering roles.

### What's here

**[tenant-sync](https://github.com/jahanvir/tenant-sync)** — A multi-tenant
integration service. Isolated per-tenant credentials, staged rollout by cohort,
classified retries with a dead-letter queue and replay, and both event-driven and
scheduled sync. The README explains why each of those exists.

**[crm-mcp](https://github.com/jahanvir/crm-mcp)** — An MCP server for a
GoHighLevel-shaped CRM. Read-only by default, because the caller is a model and a
model will sometimes be wrong.

**[ticket-router](https://github.com/jahanvir/ticket-router)** — LLM ticket
classification, plus the eval harness that says whether it actually works: labelled
dataset, per-class metrics, threshold sweep, CI regression gate.

**[flowrunner](https://github.com/jahanvir/flowrunner)** — A durable workflow engine
in Node. JSON-defined steps, conditional branching, resume-from-failure. Zero
dependencies.

**[webhook-gateway](https://github.com/jahanvir/webhook-gateway)** — Webhook
verification across vendor signature schemes, with replay protection and dead
letters. Zero dependencies.

Each repository carries a README explaining the decisions rather than restating the
code, and a `CLAUDE.md` recording the invariants that must not break.
