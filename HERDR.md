# Wiring Risk-Tiered Review into Herdr

How I run risk-tiered review inside a Herdr multi-agent workspace. Herdr gives me panes; this doc maps each review layer and risk tier to a pane, so the system runs itself and I only make approval decisions.

## The workspace

One Herdr workspace per project, four panes:

| Pane | Role |
| --- | --- |
| `<project>-lead` | Dispatches tasks, reviews PRs by tier, owns merges. Never polls workers. |
| `<project>-<task>` | Worker. One git worktree per task, one agent per worktree. Writes code, opens PRs, shepherds its own PR to green. Never merges. |
| `<project>-review` | Fresh-context reviewer. Sees diffs and PR descriptions only, never the writing session. |
| `<project>-ops` | Logs, deploys, monitoring, rollback commands. |

Coordination runs through two pieces of shared state, not through chat:

- **STATUS.md** in each worktree: the worker writes milestones, blockers, and evidence links here. The lead reads files, not pane scrollback.
- **The PR**: the single source of truth for a change. If it is not in the PR, it did not happen.

## Layer-to-pane mapping

| Layer | Who runs it | How |
| --- | --- | --- |
| 1. Pre-PR verification | Worker pane | Tests, typecheck, lint, and evidence (screenshot, repro output, preview URL) pasted into STATUS.md and the PR description before the PR opens. No proof, no PR. |
| 2. Fresh-context AI review | Review pane | A session that never saw the writing context reviews the diff and PR description only. Findings ranked by severity; each issue flagged once. |
| 3. Risk-tiered human approval | Me, via the lead | The lead surfaces the PR with its tier named. I read by tier (below), then approve or send back. |
| 4. CI and tests | GitHub Actions | Red gate blocks merge. The worker shepherds its own PR: watch CI, fix failures, push, re-request review. |
| 5. Staged rollout | Ops pane | Preview deploy per PR; feature flag or ship-dark for anything user-facing or hard to reverse. |
| 6. Monitoring | Ops pane | Error tracking and alerts watched after merge through a defined soak window. A merge is not done until it survives real traffic. |
| 7. Fast rollback | Ops pane | One-command revert or redeploy of the last good build, written in the PR description before merge. If rollback would take more than a few minutes, the PR gets split. |

## Tier-to-attention mapping

The tier decides how much of my attention a PR gets, and which panes must sign off before it reaches me:

| Tier | Reviewer pane | Lead | Me |
| --- | --- | --- | --- |
| **Tier 1** (auth, payments, migrations, deletes, public API, irreversible) | Full fresh-context review, blocking findings only | Reads the diff and the rollback plan | Full read. I approve every Tier 1 merge personally. |
| **Tier 2** (business logic with tests, flagged features, refactors, dependency bumps) | Full fresh-context review | Skims diff plus evidence | Skim plus evidence, about 5 minutes. |
| **Tier 3** (copy, docs, isolated UI, new tests, formatting) | Spot check | Summary plus green gate | Summary only. Merge on green. |

When unsure which tier, go one tier up. Tier is set by blast radius, not diff size.

## The PR lifecycle in the workspace

1. Lead writes the task brief into the worker's worktree (goal, constraints, tier guess, rollback expectation).
2. Worker builds in its worktree, runs layer 1, writes STATUS.md milestones as it goes.
3. Worker opens the PR: one change, tier named, evidence linked, rollback written.
4. Review pane runs layer 2 cold. Findings go on the PR, ranked, each flagged once.
5. Worker shepherds: fixes CI failures and blocking findings, pushes, re-requests review. Maximum three rounds; if round three does not converge, the lead re-scopes the change instead of looping.
6. Lead checks the tier gate: Tier 3 merges on summary plus green; Tier 2 gets my skim; Tier 1 waits for my full read.
7. Merge. Ops pane watches the soak window. Any escaped bug triggers the incident loop: which layer should have caught it, and that layer gets a new test, checklist item, or reviewer eval case before the incident closes.

## Rules that keep the workspace honest

- The writing agent never approves or merges its own change. The reviewer pane can request changes; it does not silently rewrite and approve.
- The lead dispatches and reviews; it never polls. Polling burns tokens and fills the lead's context with status noise. Workers write STATUS.md; the lead reads summaries and diffs.
- Cap workers per lead at 3 to 4. Past that, the lead becomes the bottleneck and review quality drops.
- Circuit breaker: if the revert rate climbs over a rolling window, every tier drops one level of automation (Tier 3 gets Tier 2 reads) until the rate recovers. Never reduce human review on a category whose revert rate is rising.
- Track two numbers: revert rate and human approvals per PR. Volume up and reverts flat or down means the system works.

## Token discipline

Workers keep context local to their worktrees. The lead reads STATUS.md summaries and PR diffs, not raw pane output. Shell output gets compressed before it reaches any agent's context, and a codebase graph serves as the shared map so agents query structure instead of re-reading files. Review quality comes from fresh context and good evidence, not from bigger context windows.
