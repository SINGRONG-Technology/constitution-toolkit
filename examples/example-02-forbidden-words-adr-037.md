# Example 02 — Forbidden words in customer-facing copy

> **Source rule**: ADR-037 framing addendum in the Shinrong Technology constitution.
> **Status**: Real, deployed, de-sensitized for publication.

---

## The prose

Our company position is that AI systems augment human workers rather than replace them. This is a brand-level commitment with real strategic consequences — we do not sell into procurement processes that use "replace headcount" as a measurable outcome, and we do not write marketing copy that promises labor reduction.

For our first eighteen months we wrote this position into a brand-style document, signed off by the founder, and shared it across the team. Marketing copy drifted anyway. A blog post got published that talked about "doing the work of three engineers without hiring them." Nobody objected at the time. We caught it three weeks later during an external interview when a journalist asked about labor displacement.

The brand-style document was theater. We compiled it.

---

## The four-axiom test

1. **Detection** — Yes. A scanner over Markdown source can search for a configured list of forbidden phrases in each shipping language. The phrase list is itself part of the rule and version-controlled.
2. **Speed** — The lint runs against approximately 1,500 content files in under 600 ms. Under budget.
3. **Exemption** — Yes, per-file via Markdown frontmatter (`forbidden_words_allow: true`). This is reserved for legal templates and historical records that must preserve the original wording. Marketing copy may never carry the exemption.
4. **Enforcement** — Violation blocks merge on every PR touching the relevant content directories.

Four yeses. The rule compiles.

---

## The compiled artifact

```yaml
id: R-006
title: External-facing copy may not use replacement-frame language about human workers
severity: redline
detect: lint
exemption: frontmatter
compiled_to: lint-forbidden-words.json
```

The compiler emits a single artifact for this rule: a lint configuration file consumed by the project's existing Markdown linter. The rule has two layered configurations:

- **WARN mode** (initial deployment): violations are flagged in PR comments but do not block merge. Used for six weeks to catch existing copy and let authors adapt without disruption.
- **STRICT mode** (after the WARN-mode soak): violations block merge by default. Strict-mode flip date is hard-coded into the lint configuration.

The phrase list is currently 23 entries across two languages. It is curated by the brand team and reviewed quarterly. The lint runs in approximately 600 ms across the entire content corpus. Adding a new phrase is a one-line PR.

---

## What we learned about exemption design

The first version of this lint accepted an exemption token via commit message: `forbidden_words_allow_in_msg: this is a historical document`. We replaced this within a week, because commit-message exemption is fundamentally substring-matched and can be defeated by anyone who controls a commit message — including legitimate authors who happen to mention the exemption phrase in an unrelated context.

The replacement uses a per-file frontmatter declaration. The file must declare the exemption inside itself, which is intentionally inconvenient: you cannot drive-by exempt someone else's content.

This design choice is documented in our internal knowledge log as KM-089 (commit-message gating considered harmful). We surface it in this example because exemption design is the single most failure-prone part of compiling a governance rule.

---

## Cost summary

- **Time to write prose**: one paragraph in a brand-style document
- **Time to compile**: two hours including the WARN/STRICT mode split
- **False positives in first month**: 14, all from historical documents that received the frontmatter exemption
- **Incidents prevented**: one customer-facing blog post and three internal marketing emails caught during WARN mode; zero violations in STRICT mode after six months
