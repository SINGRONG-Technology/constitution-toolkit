# RULES.md — Example Constitution

> This file is the canonical input to `scripts/compile-rules.mjs`. Each rule below has a YAML frontmatter block (the schema) and a body (the prose). The compiler emits machine-readable artifacts under `.compiled/`.

---

## Rule schema reference

Every rule must declare these fields:

| Field | Purpose | Allowed values |
|---|---|---|
| `id` | Stable identifier | Letters, digits, dashes, max 16 chars |
| `title` | Human-readable summary | One sentence |
| `severity` | Blocking strength | `redline` / `must-ask` / `warn` |
| `detect` | How violations are detected | `lint` / `ci-gate` / `cron` / `schema` |
| `exemption` | Token-bounded waiver mechanism | `none` / `pr-body` / `frontmatter` / `commit-msg` |
| `compiled_to` | Output artifact name | filename in `.compiled/` |

Rules without all six fields are rejected at compile time. Rules whose `detect` cannot be expressed as a deterministic check (anything described as "human judgment" or "case by case") must move to a separate `PROSE.md` until they can compile.

---

## R-001 — No leak of tenant personal data

```yaml
id: R-001
title: No customer or tenant personal data may be logged in cleartext
severity: redline
detect: lint
exemption: none
compiled_to: lint-no-pii-in-logs.json
```

Tenant personal data (names, emails, phone numbers, account identifiers) is never written to any log sink — application logs, request logs, error reporters, or analytics pipelines. The detection lint greps every `console.log`, `logger.*`, and structured-log call site for the canonical PII field names declared in the tenant schema. Violations block merge with no exemption path.

---

## R-002 — Audit trail must be append-only

```yaml
id: R-002
title: Audit trail records may never be updated or deleted in place
severity: redline
detect: ci-gate
exemption: none
compiled_to: ci-audit-append-only.yml
```

Audit trail tables and log streams are append-only. Any database migration that adds an `UPDATE` or `DELETE` permission to an audit table, or any application code that calls `prisma.auditLog.update` or `prisma.auditLog.delete`, fails the CI gate. The gate compiles to a GitHub Actions workflow that runs on every pull request and on cron every six hours against the main branch (to catch out-of-band production hotfixes).

---

## R-003 — Founder-only governance decisions

```yaml
id: R-003
title: ADR creation, schema changes, and pricing decisions require founder approval
severity: must-ask
detect: ci-gate
exemption: frontmatter
compiled_to: ci-must-ask-detect.yml
```

Any pull request that adds or modifies files matching `decisions/ADR-*.md`, `prisma/schema.prisma`, `pricing/**`, or that touches workforce-shape decisions must carry a frontmatter token `must_ask_approver: <founder-handle>` plus a linked approval artifact. Missing the token blocks merge. Exemption is per-PR via the frontmatter only; commit-message exemptions are explicitly not honored to prevent substring-match attacks (see KM-089 in the source corpus for why).

---

## R-004 — Cross-subsidy budget cap

```yaml
id: R-004
title: Per-customer infrastructure spend must stay below the declared cap
severity: redline
detect: cron
exemption: none
compiled_to: cron-budget-monitor.sh
```

For each active tenant, the rolling 30-day infrastructure cost (compute + database + storage + LLM tokens) must stay below the declared per-customer cap. The detection cron runs hourly, computes cost per tenant from the billing exports, and emits a P0 alert when any tenant exceeds 90% of cap. A second alert at 100% triggers automatic write-throttling on non-essential routes for that tenant pending founder review.

---

## R-005 — Stakeholder priority lock

```yaml
id: R-005
title: Customer welfare beats founder convenience beats internal tooling
severity: warn
detect: lint
exemption: pr-body
compiled_to: lint-stakeholder-priority.json
```

Pull requests that mention performance, reliability, or cost in their title are linted for stakeholder priority language. If the PR body claims a customer-facing improvement but the diff modifies only internal tooling files (no customer-facing route, schema, or copy), the lint warns. This is a `warn` not a `redline` because we have empirically found that priority inversions are usually communication failures, not engineering failures. The exemption mechanism is a free-text justification in the PR body (`stakeholder_priority_exempt: "internal infra unblocks customer feature X"`).

---

## R-006 — Augment-not-replace language

```yaml
id: R-006
title: External-facing copy may not use replacement-frame language about human workers
severity: redline
detect: lint
exemption: frontmatter
compiled_to: lint-forbidden-words.json
```

The lint scans every Markdown file under `content/`, `marketing/`, and `docs/public/` for forbidden words drawn from the configured list (in our case: "replace human", "headcount cut", "labor reduction", "unmanned", plus equivalents in each shipping language). Hits block merge. Exemption is per-file via frontmatter `forbidden_words_allow: true` reserved for legal templates and historical records — never marketing copy.

---

## R-007 — Cap on agent autonomy scope

```yaml
id: R-007
title: AI agents may not escalate beyond their declared role scope
severity: redline
detect: schema
exemption: none
compiled_to: schema-agent-scope.json
```

Each AI agent is declared in the canonical agent registry with a typed scope (`tenant_read`, `tenant_write`, `org_admin`, etc.). The Prisma schema constraint enforces that no `AgentRun` row may carry an `effective_scope` that is a strict superset of the declaring agent's `declared_scope`. Migrations that loosen this constraint are blocked at CI by a schema-diff check.

---

## R-008 — Audit trail interruption is a P0

```yaml
id: R-008
title: Any audit-log write failure must page on-call within five minutes
severity: redline
detect: cron
exemption: none
compiled_to: cron-audit-drift-detect.sh
```

The audit-drift cron runs every five minutes. It computes a Merkle root over the audit table for the previous five-minute window and compares it to the same window's root computed from the application's structured write stream. Mismatch — including timeouts, missing records, or hash divergence — opens an incident and pages the on-call engineer. Test mode runs the same check against a known-good corpus before each production deploy.

---

## R-101 — 100-cycle gate before automation

```yaml
id: R-101
title: No customer-facing feature ships until 100 manual service cycles are complete
severity: must-ask
detect: ci-gate
exemption: pr-body
compiled_to: ci-cycle-gate.yml
```

A pull request that introduces a customer-facing automation (any route under `/api/customer/`, any widget under `components/customer/`, or any workflow tagged `customer-facing` in its charter) must declare in the PR body: `Manual cycles before this feature: <N>`. If N < 100, the merge is blocked. Reviewers may grant exemption via `cycle_gate_exempt: <reason>` only when the feature is pure internal infrastructure that has been mis-tagged. The number is auditable later from PR history.

---

## R-102 — Verification independence

```yaml
id: R-102
title: Writer of a feature may not be the sole reviewer of its tests
severity: must-ask
detect: ci-gate
exemption: pr-body
compiled_to: ci-verification-independence.yml
```

The CI gate inspects the commit author and the PR reviewers. If the same human authored both the feature implementation and all of the test files, and no second reviewer has approved the PR, merge is blocked. Exemption via `verification_independence_exempt: <reason>` is allowed for solo-founder repositories during pre-revenue stages, but the exemption count is published in the monthly governance digest.
