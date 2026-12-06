# demiurge-parity

Product smoke / incremental integration harness for
[`demiurge`](https://github.com/egao1980/demiurge). Unit tests per repo prove
parts; this repo proves the composition.

This tree is **checkout-only**. Dependencies resolve from
`ghcr.io/egao1980/cl-systems` (never a sibling git checkout of `demiurge`).

## Stages

Each Rove file is runnable standalone. Later stages assume earlier ones pass.

| Stage | File | Default CI |
|---|---|---|
| S1 resolve | `tests/s1-resolve.lisp` | run — load `demiurge` + `/improve` + `/ingest` + `/serve` from OCI |
| S2 boot | `tests/s2-boot.lisp` | run — personal profile in a temp dir |
| S3 ingest | `tests/s3-ingest.lisp` | run — `demiurge/ingest:run-ingest` on fixtures; hash-idempotent re-run |
| S4 answer | `tests/s4-answer.lisp` | run — echo / cl-dev + mock LLM; citations assert block-id |
| S5 feedback | `tests/s5-feedback.lisp` | run — `add-case` + serve-wire (`handle-feedback-event` / MCP `record_feedback`) |
| S6 improve | `tests/s6-improve.lisp` | run — mock-LLM candidate wins, gate promotes |
| S7 durability | `tests/s7-durability.lisp` | run — child SBCL kill-and-resume (2-step journal); child registry = dependency closure of task-backend-sql + sql-backend-sqlite3 |
| S8 serve | `tests/s8-serve.lisp` | run — in-process MCP / A2A / AG-UI round-trips vs echo + mock LLM |
| S9 corporate | `tests/s9-corporate.lisp` | run — mock-tier corporate profile / tenant / OIDC / authz; live `readyz` only when `DEMIURGE_PARITY_TIER=live-corporate` |
| S10 research | `tests/s10-research.lisp` | run — B4b deep-research citations / budget footer / HITL against demiurge 0.4.1 (direct `wf:` exports; no find-symbol shim) |
| H7 repeated-activation | `tests/h7-repeated-activation.lisp` | run — same KS twice = two executions; replay executes neither; fresh run IDs |
| H7 crash-boundary | `tests/h7-crash-boundary.lisp` | run — kill before/after effect-receipt append (SBCL child); no lost/duplicate effect |
| H7 trial-isolation | `tests/h7-trial-isolation.lisp` | run — no root leak; denied op recorded; restricted catalogue reaches tools |
| H7 eval-integrity | `tests/h7-eval-integrity.lisp` | run — production feedback cannot enter holdout; confidence threshold enforced |
| H7 corporate-session | `tests/h7-corporate-session.lisp` | run — default/missing secret rejected; expired/tampered tokens rejected; Secure explicit |
| H7 ingest-failure | `tests/h7-ingest-failure.lisp` | run — extractor/embedder/store faults are typed + retryable; never zero vectors or false completion |
| H7 serve-boundary | `tests/h7-serve-boundary.lisp` | run — malformed/oversized `/feedback` and MCP `record_feedback` → 4xx / `mcp-error`; dataset unchanged |
| H7 chaos | `tests/h7-chaos.lisp` | run — SBCL child kill mid fan-out / ingest / HITL / promotion; resume has no lost or duplicate events |

## Tiers

| Tier | Gate | CI |
|---|---|---|
| `mock` | default | always (`test` job; S9 live cases skip) |
| `live-local` | `DEMIURGE_PARITY_LLM=` | skip unless set |
| `live-corporate` | compose Postgres | `parity-live` (`docker compose --profile corporate`; MinIO/collector are `--profile extras`) |

```bash
ros -e '(asdf:test-system "demiurge-parity")' -q
```

Live compose (Postgres/pgvector is required; LDAP/Keycloak are optional profiles):

```bash
docker compose --profile corporate up --wait
DEMIURGE_PARITY_TIER=live-corporate \
  DEMIURGE_CORPORATE__POSTGRES__DSN=postgres://demiurge:demiurge@127.0.0.1:5432/demiurge \
  ros -e '(asdf:test-system "demiurge-parity")' -q
```

Standalone stage:

```bash
ros -e '(asdf:load-system "demiurge-parity/tests")' \
    -e '(rove:run #p"tests/s1-resolve.lisp")' -q
```

## Demo evidence

Narrated recordings for later human review live in
[`demos/`](demos/README.md). Each demo is a directory (`demo.toml` +
`queries.md`); `./demos/run-demo.sh <name>` records `demiurge demo`
(or the one generic runner for boot/resume/corporate). S3/S5/S8/S9 run
in Rove. Checkout-only: deps from GHCR dest, no sibling
`CL_SOURCE_REGISTRY`. `deep-research` hits LM Studio or llama.cpp when a
local model is up (`DEMIURGE_PARITY_DEMO_LLM=mock` to force the scripted
backend) and SearXNG JSON on `:8888`
(`docker compose --profile search up -d --wait searxng`;
`DEMIURGE_PARITY_DEMO_WEBSEARCH=mock` uses `demos/deep-research/websearch.toml`).
Mock-tier `demiurge demo` research records against demiurge 0.4.1
(`make-research-mock-llm` — no `#<` / `illegal sharp macro character`
on `:output research-plan`). S10 Rove covers the same APIs.

```bash
./demos/run-demo.sh s2-boot
./demos/run-demo.sh s4-answer
./demos/run-demo.sh s6-improve
./demos/run-demo.sh s7-resume
./demos/run-demo.sh deep-research
./demos/run-demo.sh corporate-boot
```

CI: `.github/workflows/demo-evidence.yml` (release tags + `workflow_dispatch`).

## License

MIT
