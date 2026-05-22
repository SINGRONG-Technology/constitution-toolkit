# Why your AI governance is theater — and how to make it code

By Shinrong Technology · 2026-05-22

---

Most AI governance does not survive contact with reality.

We have looked at dozens of policies — internal ones, vendor ones, framework reference documents, even a few celebrated open-source examples. They follow the same pattern. A working group meets for two quarters. They produce a thirty-to-sixty-page PDF. An executive signs the cover page. The document is filed in a wiki. The engineering team continues building the AI system on its own track. The governance document drifts.

Then an incident occurs. The post-mortem cites the policy. The policy did not prevent the incident, because the policy was never actually running. It was prose. It existed on paper. It was theater.

We have spent three years at Shinrong Technology building something different. Our governance compiles. Every rule in our constitution must produce a deterministic artifact — a lint script, a CI gate, a cron check, or a schema constraint — before it enters the canon. If a rule cannot compile, it does not enter. If it does enter, violations block merges automatically, no human intervention required.

We call this Constitution-as-Code. Today we are open-sourcing the mechanic.

The repository is at [github.com/SINGRONG-Technology/constitution-toolkit](https://github.com/SINGRONG-Technology/constitution-toolkit). It is MIT-licensed. It is designed to fork. We are not open-sourcing our constitution — three years of company-specific learning that is part of our moat — but we are open-sourcing the compile pipeline, the schema, and three real case studies, fully de-sensitized.

This article is the argument for why you should fork it.

## The theater pattern

Walk through your own organization's AI governance document. Pick three rules at random. Now answer these questions:

- Which engineer last cited each rule by name during a design review?
- Which CI gate, lint script, or production cron currently enforces each rule?
- Which production incident in the last six months was prevented by the rule actually firing?

If your answers are vague, your governance is theater. The document exists. The engineers know it exists. Nothing is enforcing it. Drift is the default state.

This is not a moral failing of the engineering team. It is the natural endpoint of every policy artifact that does not compile. Prose drifts because nothing forces it to be re-validated against the running system. The wiki page is a static checkpoint. Production moves on without it.

The AI systems being governed are the worst possible target for this pattern. They are non-deterministic, they change behaviour with every model upgrade, and they interact with stochastic inputs from users. The window between "policy was correct" and "policy is no longer correct" can be a single deploy. A governance document refreshed quarterly cannot keep up. A governance document refreshed never has already lost.

## The mechanic

A rule enters our constitution when it can answer one question: **what deterministic artifact enforces this rule on every relevant action**?

The valid answers are four:

- **Lint** — A script that scans source files and fails the build when it finds violations
- **CI gate** — A workflow that runs on every pull request and blocks merge on violation
- **Cron** — A scheduled job that checks production state and pages on-call on divergence
- **Schema constraint** — A database or type-system invariant that makes violations literally unrepresentable

If a rule cannot be expressed as one of these four (or a layered combination), it stays in our `PROSE.md` file, clearly labelled as not yet enforceable. We do not pretend prose rules are operative. We are explicit that they are aspirational until someone compiles them.

This is a strong constraint. It rejects rules that say "human judgment is required" — not because human judgment is bad, but because such rules cannot fail. A rule that cannot fail cannot succeed either. It is a vibe, not a policy.

## The four-axiom test

Before any rule enters the constitution, we run it through four axioms.

**Axiom 1: Detection.** Can a script detect a violation without a human in the loop? If the answer is no, the rule is theater. Human-only enforcement does not scale and does not survive the writer leaving the company.

**Axiom 2: Speed.** Can the detection script run in under one second on every pull request? This is a forcing function. Slow checks get bypassed. A rule that takes thirty seconds to evaluate will be sidelined into "we run this nightly" — which is the first step toward "we used to run this nightly."

**Axiom 3: Exemption.** Is there a token-bounded, expiring waiver mechanism? Rules without escape valves get deleted. Engineers reach a point where they cannot ship and they do not understand the rule's intent, and they cut the rule rather than learn it. A bounded waiver — declared in a PR body, expiring after a configured interval, counted in the monthly digest — channels the friction into a visible accounting.

**Axiom 4: Enforcement.** Does a violation block merge by default? Suggestions are theater. Warnings are theater. Slack notifications to a channel are theater. The only enforcement that survives is the one that stops the offending change from landing.

Four yeses, the rule compiles. Any no, the rule stays in prose. We track our prose-to-compiled ratio as an operational metric. It is currently 23 compiled rules to 4 prose rules. We treat each prose rule as an open ticket against the future of our governance.

## Three cases

The toolkit ships three real case studies, fully de-sensitized. Each one walks through the original prose, the four-axiom test, the compiled artifact, the incident that motivated the compile, and the cost summary. Briefly:

**Case 1 — Audit trail interruption.** One-line redline ("audit trails must never be interrupted") compiled into five layered artifacts: a five-minute cron that computes Merkle roots, a CI gate against migrations that loosen append-only properties, a schema constraint enforcing the same at the database, a lint against application call sites, and a Cerberus verifier integrated into our PR review. Fourteen months in production. Zero audit interruptions reached production. (See `examples/example-01-audit-trail-rl7.md`.)

**Case 2 — Forbidden words in customer-facing copy.** Brand-level position ("AI systems augment human workers rather than replace them") compiled into a Markdown lint with a 23-entry phrase list, WARN mode for six weeks, STRICT after. The most interesting failure mode was in exemption design: our first version used commit-message tokens, which we replaced within a week because they are substring-matched and defeatable. The replacement uses per-file frontmatter declarations. (See `examples/example-02-forbidden-words-adr-037.md`.)

**Case 3 — The 100-cycle gate.** Anti-premature-productization rule ("no customer-facing feature ships until 100 manual service cycles are complete") compiled into a PR template requirement plus a CI gate that reads the PR body. Three features blocked over eight months. Two later shipped after the manual cycles completed. One abandoned because the cycles revealed the underlying problem was different from what we had modelled. (See `examples/example-03-cycle-gate-15i.md`.)

These are not the only rules in our constitution. They are the three we judged most useful to a forker building their own — one redline, one brand rule, one process rule.

## The dogfood test

This methodology only works if you live by it. Most AI governance frameworks fail this test. They are written for compliance — for the audit, for the regulator, for the customer questionnaire — not for operations.

Our test is simple: when our system does something wrong, do our compiled rules catch it?

Last week our local automation system committed work to the wrong git branch. Our forcing functions caught it within an hour. The compiled audit-drift cron noticed the branch divergence. The compiled identity-topology check noticed the sibling worktree collision. The compiled number-uniqueness lint flagged three separate ADR number collisions across parallel sessions. None of these were special cases written for the incident. They were rules that had been compiled for months and ran on every relevant action.

The rules survived contact with our own mistakes. That is the bar.

If your governance cannot catch your own engineering team's mistakes within a working day, it cannot catch your AI system's mistakes either. AI systems make mistakes faster and at larger surface area than human teams. Theater cannot keep up.

## What this enables

Compiled governance enables a thing that prose governance does not: confident operation of AI agents at scale.

When the rules of operation are auditable code, you can let agents take more actions, because the boundaries of those actions are deterministic. We run AI agents that draft pull requests, propose ADRs, and trigger production rollbacks. We can do this because every action they propose is filtered through the same compiled rules that filter human actions. The agents are not specially trusted. They are specially constrained, by the same artifacts that constrain us.

The category we believe is forming around this is **AI-governed company** — organizations where AI agents and humans co-govern under a compiled constitution. Not "AI tool," not "AI assistant" — companies where the AI and the policy are bound together by the same mechanic. We think this category will be the dominant model for technical organizations within five years, because no other model scales with how rapidly AI capabilities are expanding.

Microsoft shipped their Agent Governance Toolkit in April. The FINOS AI Governance Framework is gaining traction. The EU AI Act came into force. The market is converging on the insight that AI governance must execute. We are claiming a piece of that convergence: the methodology. We call it Constitution-as-Code.

## The starter kit

Fork the toolkit. The README has a four-hour quickstart. Replace the example rules with yours. Replace the example detection bodies with code that fits your stack. Keep the schema. Keep the compile pipeline. Keep the four-axiom test.

You do not need our permission. The license is MIT. You do not need to cite us. We do ask that you tell us when your governance starts compiling — we are curious how the methodology survives contact with other companies.

The first three rules you compile will be the hardest. You will discover that several of your existing rules cannot compile, and you will have a small grief period during which you must decide whether to refactor them into something detectable or admit they were theater all along.

After the first three, you will not go back. Once your governance compiles, the alternative is unbearable. You will not be able to look at another company's thirty-page PDF policy and pretend it is operative.

This is the bet. Compiled governance is the only AI governance that scales. We have run the experiment for three years. The toolkit is the seed. Fork it.

---

**[github.com/SINGRONG-Technology/constitution-toolkit](https://github.com/SINGRONG-Technology/constitution-toolkit)** · MIT

Shinrong Technology Co., Ltd. operates [aBOS](https://sr-tec.com) — a multi-tenant decision-quality system for AI-governed companies. Contact: ops@srtec.com.
