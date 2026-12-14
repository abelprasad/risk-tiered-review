# Risk-Tiered Review

My system for reviewing agent-written code by risk, not by line count. When agents write most of the code, machines do the reading, the human judges risk, and mistakes are made fast to undo.

Modeled on Anthropic's Claude Code team practice: merged PRs more than doubled while the revert share fell over 40%.

## The idea in one paragraph

Every change passes seven layers: pre-PR verification by the writing agent, fresh-context AI review, risk-tiered human approval, CI and tests, staged rollout, monitoring, and fast rollback. Human reading time is allocated by blast radius, not diff size. A 5-line database migration gets a full read; a 400-line test file gets a summary and a green gate. The agent that writes code never approves or merges its own change. Every bug that escapes answers one question, "which layer should have caught this?", and that layer gets upgraded.

## Risk tiers

- **Tier 1, full human read:** auth and sessions, payments, database migrations, deletes, public API or schema changes, anything irreversible.
- **Tier 2, skim plus evidence:** business logic with tests, features behind a flag, refactors with green tests, dependency bumps with changelogs checked.
- **Tier 3, summary plus green gate:** copy and content, isolated UI tweaks, new tests, docs, formatting.

## Install

As a Claude Code skill:

```bash
npx skills add https://github.com/abelprasad/risk-tiered-review
```

Or copy `SKILL.md` into your agent's skills directory.

This skill also lives in my [dev-rules](https://github.com/abelprasad/dev-rules) repo alongside the rest of my workflow.

## Running it in Herdr

[HERDR.md](HERDR.md) maps every review layer and risk tier to a pane in my Herdr multi-agent workspace: worker panes self-verify and shepherd their PRs, a fresh-context reviewer pane runs layer 2 cold, the lead surfaces PRs by tier, and I approve. STATUS.md files and PRs are the shared state; the lead never polls.

## License

MIT
