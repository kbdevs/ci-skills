<h1 align="center">ci-skills</h1>

<p align="center">
  An agent skill that makes your CI faster without cutting coverage,<br>
  and proves it with historical replays and before/after numbers.
</p>

<p align="center">
  <img src="docs/ci-replay-waterfall.png" alt="Structural CI levers cut replay 42%. Mean check + merge-queue time across 1,366 merges (lower is better). Baseline 11m42s, Leaf fixes -131s, Stage+cache -121s, Hosted gate -22s, Baked clone -22s, Replay 6m46s." width="820">
</p>

<p align="center"><sub>1,366-PR + merge-queue replay from using this skill on one team's CI. Read <a href="#what-the-numbers-mean">what the numbers mean</a> before you quote them.</sub></p>

## What it is

[`ci-improve`](skills/ci-improve/SKILL.md) is a skill for a coding agent. It traces real PR and merge-queue runs, computes the zero-work DAG floor before tuning leaf jobs, catches silently broken remote caches, applies leaf and structural pipeline levers without dropping shipping gates, and proves the change with historical DAG replays and before/after numbers.

It is plain instructions in one file. There is nothing to build or run.

## Install

Copy the skill folder into your agent's skills directory.

```bash
git clone https://github.com/kbdevs/ci-skills.git
mkdir -p ~/.claude/skills && cp -R ci-skills/skills/* ~/.claude/skills/
```

For one repo only, copy it into that repo's `.claude/skills/` or `.agents/skills/` instead. Check your agent's docs if it keeps skills somewhere else.

## Try it on your CI

Paste this into your coding agent. It reads only; nothing changes until you say so.

```text
Use the ci-improve skill. Audit this repo's CI:
1. Use gh to pull the last 200+ merged PRs (pairing PR checks and merge-queue runs, counting overlap once) and report mean, median, P90, and P95 split into queue wait, checkout, routing, job execution, and final gate wait.
2. Compute the zero-work DAG floor by replaying those runs with every job set to 1 second, so we see what leaf tuning can and can't reach.
3. Check whether remote caches actually replay tasks in build logs (not just cache-server hit counters).
4. List the top leaf fixes and structural levers with file/line targets and replayed savings, separating anything that changes stage policy or costs more compute.
Report first. Do not change anything.
```

When you do change something, the skill asks the agent to evaluate overlapping changes via a historical DAG replay over real PRs (never summing parallel savings), keep raw samples, and report elapsed time and summed runner time side by side.

## What it covers

- **Whole-lifecycle baseline & zero-work floor.** Pairs PR checks with merge-queue runs, separates mean/median/P95 to catch tail-skewed lanes, and replays 1-second jobs to expose routing, runner boot, and two-stage overhead before micro-optimizing tests.
- **Leaf & cache verification.** Checks build-tool replay counts (`FULL TURBO`, Gradle `FROM-CACHE`) against local storage fixtures instead of trusting cache-proxy hit metrics (catches silent HTTP 500s and duplicate storage reads); trims checkouts with sparse fetches and speeds static checks with single-pass `git ls-files`, literal pre-filters before AST parsing, and LPT scheduling.
- **Structural levers (zero dropped gates).** Scopes heavy specialized lanes to the merge queue while keeping fast high-signal gates on PRs, shards monorepo workspace checks with exact task-set parity diffs, seeds PR/merge-queue build caches read-only from `main`, bakes bare git clones into runner images (with tracing off around tokens), and moves tiny aggregator gates onto instant hosted runners.
- **Guardrails.** Unknown or unparseable changes fail open to the full suite. Moving or deleting a required shipping gate needs the owner's go-ahead. Flakes are fixed at the cause (fake clocks, bounded transient HTTP 5xx retries), never hidden behind test retries.
- **Proof & delivery.** Historical DAG replay over real PRs plus matched hosted/local benchmarks, keeping replays, hosted runs, local timings, and reliability fixes visibly separate.

## Earlier leaf-level example

<p align="center">
  <img src="docs/ci-improvements.png" alt="CI is up to 97% faster. Before and after bars for eight CI steps, from memory tests at 8m10s to 4m24s down to an image scan at 77s to 2s." width="820">
</p>

## What the numbers mean

Both charts come from applying this skill to one team's CI. Treat them as examples of the method, not universal benchmarks.

- **Waterfall chart (above):** Historical DAG replay of 1,366 real merged PR + merge-queue pairs (baseline mean 11m 42s; zero-work 1-second-job floor 2m 35s). Each step is the exact marginal change in the combined replay, so overlapping savings are never double-counted. These are replay estimates prior to hosted post-merge verification, and the final two steps assume a hosted final-gate runner and pre-baked runner image.
- **Earlier bar chart:** Single before/after hosted and local step measurements on different merge trees; rows are different parts of CI and are not additive. Sharding finishes sooner while using slightly more summed runner time.

## Layout

```text
skills/
  ci-improve/
    SKILL.md
docs/                     # charts used in this README
```

## License

[MIT](LICENSE)
