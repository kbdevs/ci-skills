<h1 align="center">ci-skills</h1>

<p align="center">
  Agent skills that make your CI and local commits faster—first without cutting
  coverage, and when test sprawl takes over, by pruning ~90% down to a
  high-signal lean core—backed by real before/after numbers.
</p>

<p align="center">
  <img src="docs/test-prune-roots.png" alt="Cut 91% of tests across 7 roots. 17,775 to 1,631 test files (-5.76M lines). Phone 4,255 to 357 (-92%), Packages and scripts 3,545 to 468 (-87%), Desktop app 2,901 to 256 (-91%), API 2,698 to 202 (-93%), Web 2,180 to 139 (-94%), iOS 1,098 to 115 (-90%), Internal tools 1,098 to 94 (-91%)." width="820">
</p>

<p align="center"><sub>Repo-wide lean-core test cut using <code>test-prune</code> (17,775 → 1,631 test files across 7 roots, −5.76M net lines, all CI shipping gates preserved). Read <a href="#what-the-numbers-mean">what the numbers mean</a> before you quote them.</sub></p>

## What's inside

Two plain-instruction skills for any coding agent (nothing to build or run):

- **[`ci-improve`](skills/ci-improve/SKILL.md)** — Makes CI faster **without dropping shipping gates**: traces real PR and merge-queue runs, computes the zero-work 1-second DAG floor, catches silently broken remote caches, applies leaf and structural pipeline levers, and proves gains with historical DAG replays.
- **[`test-prune`](skills/test-prune/SKILL.md)** — Audits what share of your repo is test code vs what actually gates CI, defines a ~10% high-signal lean core (security, billing, privacy, migrations, wire contracts, live staging smoke), strips pre-commit hooks to `<1s` format-only, retires permanently-red unmonitored nightlies, executes disjoint per-root cut PRs safely, and measures local hook, nightly, and steady-state CI impact honestly.

## Install

Copy both skill folders into your agent's skills directory.

```bash
git clone https://github.com/kbdevs/ci-skills.git
mkdir -p ~/.claude/skills && cp -R ci-skills/skills/* ~/.claude/skills/
```

For one repo only, copy them into that repo's `.claude/skills/` or `.agents/skills/` instead. Check your agent's docs if it keeps skills somewhere else.

## Try them on your repo

### 1. Audit test sprawl (`test-prune`)

Reads only; nothing is deleted until you approve the scope.

```text
Use the test-prune skill. Audit our whole test surface:
1. Count test files, test LOC, % of total LOC, and fixtures per root, and map which tests actually gate PR / merge-queue CI vs local hooks vs scheduled nightlies.
2. Check whether tsconfig/linters compile unexecuted tests, pull local pre-commit hook timings/bypass rates, and check the last 5-10 runs of any nightly test workflows.
3. Propose a ~10% lean core (keeping security, billing, privacy, migrations, wire contracts, and staging smoke) plus format-only pre-commit and retiring any permanently-red nightlies.
Report the audit table first. Do not delete anything until I approve.
```

### 2. Audit CI pipeline speed (`ci-improve`)

Reads only; nothing changes until you say so.

```text
Use the ci-improve skill. Audit this repo's CI:
1. Use gh to pull the last 200+ merged PRs (pairing PR checks and merge-queue runs, counting overlap once) and report mean, median, P90, and P95 split into queue wait, checkout, routing, job execution, and final gate wait.
2. Compute the zero-work DAG floor by replaying those runs with every job set to 1 second, so we see what leaf tuning can and can't reach.
3. Count which job finishes last in each run, then time every check inside the most frequent one.
4. Check whether remote caches actually replay tasks in build logs (not just cache-server hit counters), and explain any zero hit rate.
5. List the top leaf fixes and structural levers with file/line targets and replayed savings, separating anything that changes stage policy or costs more compute.
Report first. Do not change anything.
```

## What `test-prune` sped up

<p align="center">
  <img src="docs/test-prune-speed.png" alt="What cutting 91% of tests sped up. Pre-commit hook 5m 18s p90 to 0.8s (-99.7%), broken nightlies 82m/night to 0m (-100%), CI git checkout 42.9s to 27.5s (-36.0%), steady branch CI mean 2m 59s to 2m 21s (-21.2%), steady median 2m 50s to 2m 20s (-17.6%), static checks 90.8s to 82.9s (-8.7%), test files kept 17,775 to 1,631 (-90.8%), net diff -5.76M lines across 32,784 files." width="820">
</p>

## Earlier `ci-improve` examples (zero gates removed)

<p align="center">
  <img src="docs/ci-replay-waterfall.png" alt="Structural CI levers cut replay 42%. Mean check + merge-queue time across 1,366 merges (lower is better). Baseline 11m42s, Leaf fixes -131s, Stage+cache -121s, Hosted gate -22s, Baked clone -22s, Replay 6m46s." width="820">
</p>

<p align="center">
  <img src="docs/ci-improvements.png" alt="CI is up to 97% faster. Before and after bars for eight CI steps, from memory tests at 8m10s to 4m24s down to an image scan at 77s to 2s." width="820">
</p>

## What the numbers mean

All charts come from applying these skills to one team's monorepo. Treat them as examples of the method, not universal benchmarks.

- **Lean-core test cut (`test-prune`, top two charts):** Verified git tree recount across 10 merged PRs: `17,775 → 1,631` strict test files (`−90.8%`) and `5.67M → 558k` strict test LOC (`−90.2%`) across 7 targeted roots (`18,207 → 2,117` / `−88.4%` repo-wide including an already-pruned mobile root), totaling **32,784 files deleted** and **−5.76M net lines** (including 14k+ golden fixtures and ~400 orphaned helpers). Every required CI shipping gate (security tests, release-compat decoders, live staging smoke, release journeys, static/dead-code checks, safety-critical tests) stayed green. Local pre-commit hooks dropped from `5m 18s` p90 (with `43m+` hangs and 30% bypass rate) to `0.8s` format-only; 3 permanently-red unmonitored nightly suites (`82m/night`) were deleted; steady-state branch CI (post cold-cache warmup) dropped `2m 59s → 2m 21s` mean (`<=400s`, `n=22` vs `480`) and `2m 50s → 2m 20s` median (`n=25` vs `488`), led by `git checkout` (`42.9s → 27.5s`, `−36%`) and static checks (`90.8s → 82.9s`, `−8.7%`). Note the small early post-merge steady-state sample (`n=25`).
- **Waterfall chart (`ci-improve`):** Historical DAG replay of 1,366 real merged PR + merge-queue pairs (baseline mean 11m 42s; zero-work 1-second-job floor 2m 35s). Each step is the exact marginal change in the combined replay, so overlapping savings are never double-counted. These are replay estimates prior to hosted post-merge verification, and the final two steps assume a hosted final-gate runner and pre-baked runner image.
- **Earlier bar chart (`ci-improve`):** Single before/after hosted and local step measurements on different merge trees; rows are different parts of CI and are not additive. Sharding finishes sooner while using slightly more summed runner time.

## Layout

```text
skills/
  ci-improve/
    SKILL.md              # pipeline DAG, cache replay, sharding & structural levers (zero dropped gates)
  test-prune/
    SKILL.md              # audit test sprawl, cut ~90% to a lean core, format-only hooks & honest timing
docs/                     # charts used in this README
```

## Credits

Some `ci-improve` ideas (Perfetto traces, time budgets and breaking code on purpose to test selection) come from [Rajat Gupta's list of 59 CI/CD optimizations](https://x.com/0xRajat/status/2135684988943376757).

## License

[MIT](LICENSE)
