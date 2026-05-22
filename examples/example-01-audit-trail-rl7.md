# Example 01 — Audit trail interruption

> **Source rule**: redline RL7 in the Shinrong Technology constitution.
> **Status**: Real, deployed, de-sensitized for publication.

---

## The prose

> "Audit trails must never be interrupted."

One sentence. This is what a hundred-page AI policy reduces to when you finally write the part that matters.

For about six months, this rule existed only as prose. It was cited in design reviews. It was nodded to during retrospectives. It did not prevent a single incident, because nothing was running it. We had appended the phrase to our redline list and considered the work done.

Then an incident occurred. An optimisation pass to our database migration tooling silently dropped an audit table during a backfill. The drop was reversible because we kept a parallel write stream, but the recovery cost about eight engineering hours and the root cause was "the rule existed, the enforcement did not."

We compiled the rule that week.

---

## The four-axiom test

1. **Detection** — Yes. A cron job can compute a Merkle root over the audit table for each five-minute window and compare it to the root computed from the application's structured write stream. Divergence is a violation.
2. **Speed** — The full check runs in approximately 800 ms against a 30-day retention window. Under the one-second budget.
3. **Exemption** — None. Audit interruption is a redline. The rule cannot be temporarily waived.
4. **Enforcement** — Cron failure pages the on-call engineer within five minutes. PR-time CI rejects any migration that adds `UPDATE` or `DELETE` permissions to audit tables. Schema-diff rejects any constraint that loosens append-only properties.

Four yeses. The rule entered the constitution.

---

## The compiled artifacts

```yaml
id: R-008
title: Any audit-log write failure must page on-call within five minutes
severity: redline
detect: cron
exemption: none
compiled_to: cron-audit-drift-detect.sh
```

The compiler emits five separate enforcement artifacts from this single rule:

1. `cron-audit-drift-detect.sh` — runs every five minutes against production
2. A CI gate (`ci-audit-append-only.yml`) that rejects migrations adding mutation permissions to audit tables
3. A schema constraint (`schema-audit-append-only.json`) enforcing the same at the database layer
4. A lint rule (`lint-audit-write-callsites.json`) that flags any application code calling `update` or `delete` on audit tables
5. A Cerberus verifier that flags audit gaps during pull-request review

The cron job is the live enforcement. The other four are layered defense. We have run this configuration for fourteen months. Zero audit interruptions have reached production.

---

## What the rule does not say

A rule that compiles is precise. The audit-trail rule does not say "audit trails are important." It does not say "audit trails should be preserved where possible." Both of those are theater — they cannot fail.

The rule says: "any write failure pages on-call within five minutes." That can fail. The cron either fires within five minutes of a divergence or it does not. We log every firing and every miss. The miss rate is the operational SLO for this rule.

---

## Cost summary

- **Time to write prose**: ten minutes
- **Time to compile**: two engineer-days across one week (cron, two CI gates, schema constraint, lint, Cerberus integration)
- **Incidents prevented since deployment**: at least three confirmed (one would have been a P0)
- **Maintenance**: zero new touches in fourteen months; one false-positive resolved by improving the Merkle window definition
