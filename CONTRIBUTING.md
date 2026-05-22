# Contributing

Thank you for considering a contribution. This toolkit is small by design — the value is in the mechanic, not in feature count. Most contributions should make the compile pipeline stricter, not the rule set larger.

## Philosophy

We are not trying to build a comprehensive AI governance framework. We are demonstrating one mechanic: **every rule compiles**. If a contribution does not advance that mechanic, it probably belongs in a fork rather than this repo.

## What we accept

- **Bug fixes** in `scripts/compile-rules.mjs` or the demo workflow
- **Additional output targets** for the compiler (e.g. GitLab CI, Bazel, pre-commit hooks)
- **Sharper case studies** in `examples/` — real incidents, real compiled rules, real diffs
- **Documentation improvements** that reduce friction for forkers
- **Rule schema enhancements** that make rules more machine-readable

## What we typically decline

- **More example rules** in `RULES.md` — eight redlines plus two product rules is enough to demonstrate the schema. Adding more dilutes the demonstration.
- **GUI / dashboards / hosted services** — the toolkit must remain text-first and forkable.
- **Plugin systems** — add a new output target by adding code, not by adding a plugin protocol.
- **Vendor-specific integrations** — if it ties the toolkit to one CI provider beyond what is necessary for the demo, it goes in your fork.

## Pull request checklist

Before opening a PR:

- [ ] `node scripts/compile-rules.mjs` runs without errors against the existing `RULES.md`
- [ ] If you changed the schema, the example rules still compile
- [ ] If you added an output target, it is documented in `README.md`
- [ ] If you changed the demo workflow, the rule-enforcement.yml still rejects a deliberately violating PR
- [ ] You ran your contribution through the four-axiom test (see `MANIFESTO.md` §3)

## Filing issues

Issues are welcome but please come with a reproduction case. "Our governance is theater" is not actionable for us. "Compile failed on macOS with Node 18.17 against the example RULES.md" is.

## Code of conduct

Be technical, be specific, be brief. Personal attacks, harassment, and off-topic political debates are not welcome. We will close issues and ban accounts that engage in any of those without further discussion.

## License

By contributing, you agree that your contribution is licensed under the MIT License (see `LICENSE`).
