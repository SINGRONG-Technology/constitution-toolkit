# Example 03 — The 100-cycle gate against premature automation

> **Source rule**: §15I in the Shinrong Technology constitution.
> **Status**: Real, deployed, de-sensitized for publication.

---

## The prose

> "No customer-facing feature ships until 100 manual service cycles are complete."

This rule came out of watching three startups (two of ours, one a portfolio company we advised) build automation for problems they had never personally handled. In each case the automation looked correct on paper. In each case it failed in production because the engineer building the automation had no model of the actual failure modes of the underlying process.

The rule is anti-premature-productization. Before you write an algorithm to handle a customer interaction, handle one hundred of those customer interactions yourself. Then write the algorithm.

For two months this rule existed in the team handbook. Engineers cited it during design reviews. It did not prevent a single premature feature, because nothing was running it. We were on track to ship two features that had never been done manually by anyone.

We compiled the rule the day we noticed.

---

## The four-axiom test

1. **Detection** — Yes. A CI gate inspects every PR that touches customer-facing code paths and requires a declaration of the manual cycle count in the PR body. The cycle count is auditable from the team's service log.
2. **Speed** — The gate runs in under 200 ms — it is a regex against the PR body. Under budget.
3. **Exemption** — Yes, per-PR via the PR body (`cycle_gate_exempt: <reason>`). Reserved for pure internal infrastructure that has been mis-tagged as customer-facing.
4. **Enforcement** — Violation blocks merge.

Four yeses. The rule compiles.

---

## The compiled artifact

```yaml
id: R-101
title: No customer-facing feature ships until 100 manual service cycles are complete
severity: must-ask
detect: ci-gate
exemption: pr-body
compiled_to: ci-cycle-gate.yml
```

The compiler emits a GitHub Actions workflow that runs on every PR touching the configured customer-facing paths. The workflow:

1. Reads the PR body
2. Greps for the canonical token: `Manual cycles before this feature: <N>`
3. If absent, comments on the PR with a template and fails
4. If present but `N < 100`, fails with a clear error
5. If exemption is declared (`cycle_gate_exempt:`), records the exemption count for the monthly governance digest and passes

The exemption count is public. A team that grants itself frequent exemptions will be visible at the next governance review. This is by design: the rule is not "block all PRs forever" but "make premature productization expensive enough to notice."

---

## A note on what counts as a "cycle"

The hardest part of this rule was operationalizing the word "cycle." A cycle is one complete service interaction with one customer or operator — call answered, customer issue resolved, follow-up sent. It is not a unit test, not a dogfood interaction with a colleague, not a synthetic scenario.

The number is auditable because the team logs each service interaction in a shared tracker. The PR author cites a range of tracker IDs in the cycle-count declaration. Cheating the rule is possible but very visible.

We have run this gate for eight months. Three features have been blocked by it. Two of those features were later shipped after the team completed the manual cycles. The third was abandoned after the manual cycles revealed that the underlying problem was different from what we had modelled.

---

## What the rule does not say

The rule does not say "automation is bad." It says "automation before you understand the manual process is bad." We have plenty of automation. Every piece of it has at least 100 documented manual cycles behind it.

---

## Cost summary

- **Time to write prose**: half a paragraph in §15I
- **Time to compile**: one engineering afternoon (PR template, CI gate, exemption mechanism, digest integration)
- **Features blocked**: three (two later shipped after cycles completed; one abandoned)
- **Features the rule did not block but should have**: zero, as far as we can audit
- **Exemptions granted**: twelve over eight months, all reviewed and accepted by the founder
