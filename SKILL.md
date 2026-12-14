# Risk-Tiered Review

Review is risk allocation, not reading every line. When agents write most of the code, machines do the reading, the human judges risk, and mistakes are made fast to undo. Modeled on Anthropic's Claude Code team practice (claude.dev, Oct 15, 2026): merged PRs more than doubled while the revert share fell over 40%.

Use this skill on every agent-written change: Claude Code sessions, subagent work, and any PR where the diff is bigger than the human will fully read.

## The seven layers

Run every change through all seven. Each layer catches some problems and misses others; rollback handles the rest.

1. **Pre-PR verification.** The writing agent proves its work before showing it: tests run, typecheck clean, lint clean, plus a screenshot, repro output, or before/after evidence. No proof, no PR.
2. **Fresh-context AI review.** A session that did not write the code reviews the diff and the PR description only. Same-context review agrees with itself and catches nothing.
3. **Risk-tiered human approval.** The human reads by risk tier, not by line count (tiers below).
4. **CI and tests.** The automated gate that catches what review misses. A red gate blocks merge, no exceptions for agent-written code.
5. **Staged rollout.** Feature flags, preview deploys, or ship-dark for anything user-facing or hard to reverse.
6. **Monitoring.** Error tracking and alerts watched after merge. A merge is not done until it has survived real traffic or a defined soak window.
7. **Fast rollback.** One-command revert, flag flip, or redeploy of the last good build. If rollback takes more than a few minutes, the PR was too big.

## Separation of duties

- The agent that writes code never approves or merges its own change.
- The reviewing agent can comment and request changes; it does not silently rewrite and approve.
- The human is the only approver. One human in the loop is the target; zero-human merge requires circuit breakers first.

## Risk tiers

**Tier 1, full human read:** auth and sessions, payments and money movement, database migrations, deletes and data loss paths, public API or schema changes, security-sensitive code, anything irreversible.

**Tier 2, skim plus evidence:** business logic with tests, new features behind a flag, refactors with green tests, dependency bumps with changelogs checked.

**Tier 3, summary plus green gate:** copy and content changes, isolated UI tweaks, new tests, docs, formatting.

When unsure which tier, go one tier up. Tier is set by blast radius, not diff size: a 5-line migration is Tier 1, a 400-line test file is Tier 3.

## PR shape

- One change per PR. Small enough that reverting it is boring.
- The writing agent drafts the description: what changed, what is risky, how it was verified, how to roll back.
- Link the evidence: test output, screenshot, preview URL.
- Name the tier in the description so the human knows what kind of read it needs.

## Review must converge

- The reviewer flags each issue once. Re-flagging code that was present at first pass is noise; Anthropic measured 59% of repeat flags were exactly that.
- Cap review rounds. If a PR passes three rounds without converging, stop and re-scope the change instead of looping.
- Findings are ranked by severity; only blocking findings block.

## The incident loop

- Every bug that escapes to production gets one question: which layer should have caught it?
- The answer becomes a test, a checklist item, or a reviewer eval case in that layer. No incident closes without its layer upgraded.
- Track two numbers: revert rate and human approvals per PR. Volume up and reverts flat or down means the system works. Reverts rising means tighten tiers before adding automation.

## Circuit breakers

- If revert or incident rate rises over a rolling window, drop one tier of automation: Tier 3 changes get Tier 2 reads until the rate recovers.
- Never move a category to less human review while its revert rate is climbing.

## Boundaries

- At work (Ascensus): generic templates and scaffolds only, filled in locally. No company code, checklists, reports, or repo names leave the work machine.
- This skill governs how changes are reviewed, not what gets built. Pair it with the laziness ladder for scope decisions.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
