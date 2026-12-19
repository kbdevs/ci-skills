---
name: ci-improve
description: Reduce CI wait or compute by measuring PR and merge-queue baselines, computing the zero-work DAG floor, verifying remote cache replays, applying leaf and structural pipeline levers, and proving gains with historical replays and hosted runs.
---

# Improve CI

Reduce the user's stated metric. Preserve test coverage, release proof, and trust
boundaries. Read the repository's rules and current workflows first.

## Establish the baseline

Measure the whole CI lifecycle, not one lucky run. For repositories with a merge
queue, pair each pull request's checks with its merge-queue run and count
overlap once. Exclude draft, review, and idle wait outside CI. Record source
SHAs, events, runner classes, cache states, attempts, job IDs, and timestamps.

Separate queue wait, setup, checkout, routing, test execution, final gate wait,
critical-path elapsed time, and summed runner time. Report mean, median, P90,
and P95 together: a heavy specialized lane (for example mobile builds hitting
under 10% of PRs) can dominate P95 while leaving median untouched.

Before tuning leaf jobs, compute the **zero-work DAG floor**: replay the
historical sample with every job's execution time set to 1 second. Whatever time
remains comes purely from routing serialization, runner cold boots, final gate
startup, and running two stages. If that floor is close to or above the user's
target, leaf tuning alone cannot reach it—plan structural pipeline levers up
front.

Also check **test-surface tax**: what share of repository LOC is test code, how
many of those tests actually run in PR/merge-queue CI, whether typecheck/lint
compiles unexecuted tests, whether pre-commit hooks run slow unit tests, and
whether nightly test workflows are permanently red and unmonitored. When dead
test bloat dominates checkout, typecheck, or local commit latency, use the
companion `test-prune` skill (requires explicit owner approval).

Pick the bottleneck from that trace. Read its callers, inputs, outputs, and
consumers before changing it. Save the baseline and raw samples without secrets
or user data.

## Remove the cause

Choose the smallest change supported by the baseline, starting with leaf defects
and escalating to structural levers when the DAG saturates:

### Leaf and cache fixes
- **Verify remote cache replays, not server hit counters.** Never trust a cache
  proxy's hit count alone. Compare it against the build tool's actual task reuse
  count (such as Turbo `FULL TURBO`, Gradle `FROM-CACHE`, or `sccache` hits).
  Reproduce downloads with the real tool binary against a local storage fixture
  to catch silent HTTP 500s, broken response streaming headers, or duplicate
  storage reads.
- **Reuse existing outputs and bound caches.** Prove identical input identity
  and preserve scan or build contents (for example passing a current-job SBOM to
  a scanner). Bind every relevant input—workflow, toolchain, lockfile, and
  shared config—into cache keys. Separate trusted writers from untrusted
  readers, cap cache size, and keep cold and warm results separate.
- **Trim checkouts and static scans.** Sparse-checkout single-purpose and
  routing jobs to only the files or trees they read. Reuse a single tracked file
  list (`git ls-files`) across static/doc checks, run cheap literal pre-filters
  before AST parsing, and schedule independent rules longest-processing-time
  first across runner cores.
- **Select affected work safely.** Select tests and checks from actual
  dependency and fixture inputs. Unknown imports, missing history, deleted
  files, and parse failures must fail open to the full affected suite. Avoid
  allocating runners or installing tools for work the plan skips.
- **Fix flakes at the root.** Replace wall-clock timer races in tests with fake
  clocks and bound retries only on transient upstream HTTP 5xx during metadata
  fetches. Never add test retries or skips to hide a real defect.

### Structural pipeline levers (zero gates removed)
- **Scope the PR stage vs merge queue.** When both stages run the same heavy
  specialized lanes, keep fast high-signal gates (static checks, security,
  migrations, core app) on every PR push and mark heavy specialized lanes
  merge-queue-only so they still run and block merge before `main` without
  doubling PR wait. Require owner sign-off when changing stage policy.
- **Shard critical-path workspace jobs.** Split slow monorepo check jobs into
  balanced package or file shards using measured timings. Diff the executed task
  lists before and after to prove their union runs every task exactly once.
- **Seed caches and git clones from `main`.** Restore bounded, input-keyed build
  outputs written by `main` pushes read-only on PRs and merge groups without
  skipping tasks. Bake a bare clone of `main` into custom runner VM images so
  checkouts fetch only the delta—and turn shell tracing off (`set +x`) around
  any seed token.
- **Keep short gates off slow-booting pools.** Run lightweight routing or final
  aggregator jobs on instant hosted runners instead of waiting behind heavy
  self-hosted VM boots, and record the exact per-run cost tradeoff.

Moving or deleting a required shipping gate changes coverage policy and needs
explicit owner authorization. A raised performance budget or idle warm runner
pool is a tradeoff to present with cost, not a free speedup.

## Prove the change

Build independent structural levers in isolated worktrees/clones and review each
one for coverage parity, cache invalidation, failure propagation, and secret
hygiene (never leak tokens into image-bake or setup traces).

- **Historical DAG replay:** For multi-lever or structural work, replay the
  exact modified dependency graph over the same historical PR + merge-queue
  pairs. Never sum overlapping job savings; note when speeding one parallel
  branch shifts attributed critical-path share onto sibling categories.
- **Direct comparisons:** Compare the same source, runner class, event, and
  cache state when possible, listing every difference when they cannot match.
  Keep individual samples, alternate baseline and candidate runs for noisy
  trials, and reject results inside baseline noise.
- **Compute vs wait:** Report elapsed time and summed runner time together for
  sharding or parallelism changes. Do not price runner-seconds as dollars
  without the actual billing model.

## Deliver

Save the change, a short result, and an evidence table with source links, units,
before/after values, sample size, and limits. Label each result explicitly as a
hosted run, local measurement, historical replay, or model—never present a
replay as a post-merge hosted measurement. Keep inconclusive trials and flake
fixes separate from speed results, and never generalize one lane's result to the
whole pipeline.

If asked for a post or chart, use measured or explicitly labeled replay
comparisons with direct labels and a zero baseline. Put sample limits in the
post text, not on the image. Keep estimates visibly separate. Draft copy and
portable instructions without internal names, keys, or private evidence links.
Publishing requires the user's requested destination and scope.
