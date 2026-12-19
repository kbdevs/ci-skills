---
name: test-prune
description: Audit a repository's test surface against what actually gates CI, cut ~90% of low-signal test sprawl down to a high-signal lean core, strip pre-commit hooks to format-only, retire permanently-red unmonitored nightlies, and prove the before/after impact honestly.
---

# Prune Test Sprawl to a Lean Core

Cut dead and low-signal test volume without weakening real shipping protection.
Deleting tests and changing hook or nightly workflows modifies coverage policy:
audit first and wait for explicit owner approval before removing anything.

## Audit before cutting

Measure the whole test surface across every root or workspace before proposing a
single deletion. Never guess which tests actually protect merges.

1. **Inventory every root.** Count strict test files, test LOC, `% of total LOC`,
   golden/snapshot fixtures, and test helper modules per root/package.
2. **Map where tests actually execute.** Separate tests that gate pull requests
   and the merge queue from tests that only run in local hooks, manual dispatch,
   or scheduled nightlies.
3. **Measure the hidden tax of unexecuted tests:**
   - Check whether `tsconfig.json`, linters, or static analyzers include all
     test files on every typecheck and lint pass.
   - Pull local pre-commit hook metrics (p50, p90, max runtime, and `--no-verify`
     bypass rate) if available, and inspect hook configs for unit tests, DOM
     render runners, or slow linters running on every commit.
   - Check the last 5–10 runs of every scheduled/nightly/postsubmit test
     workflow. Flag workflows that are permanently red, alert nobody, and gate
     nothing.
   - Check CI checkout time and file counts when large fixture directories sit
     in git.

Present a single audit table (area, test files, test LOC, `% of area LOC`, what
runs in PR/merge-queue CI, hook/nightly health) and ask the owner to approve:
- Target scope (which roots to prune and target lean-core ratio, e.g. ~10%).
- Whether local pre-commit hooks become strictly format-only (`<1–2s`).
- Which permanently-red unmonitored nightly workflows to delete.

## Define the ~10% lean core

Keep tests that guard irreversible or high-stakes failures. Cut tests that
restate UI layout or mock implementation details.

### Keep
- **Security and auth:** authentication, sessions, passwords, permissions/RBAC,
  secrets, CORS, OAuth state, and webhook signature verification. Keep this core
  fast, dependency-free (no DB/network), and gated on every PR.
- **Money and state integrity:** billing, purchases, webhooks, credits,
  entitlements, and ledgers.
- **Privacy and safety invariants:** tenant/workspace isolation, erasure/delete
  guarantees, locked/private data boundaries, and safety-critical domain logic.
- **Storage and wire contracts:** database migration safety (against a real DB
  engine), generated-type adoption, wire/schema compatibility decoders, and
  cross-client conformance fixtures.
- **Release proof:** live staging E2E smoke tests and explicit release-dispatch
  device/user journeys.
- **Core crash guards:** startup boot paths and primary end-to-end send/stream
  or transaction loops.

### Cut
- **UI/DOM render sprawl:** jsdom/DOM component render tests, per-screen layout,
  row-height, geometry, and snapshot restatements. UI changes prove themselves
  with PR screenshots and live staging smoke.
- **Mock-heavy internal tests:** tests dominated by module mocks (`vi.mock`,
  stubbed internals) that break on refactors without catching user-facing bugs.
- **Dead fixtures and orphaned helpers:** massive golden-fixture trees and test
  utilities whose only callers are deleted tests.
- **Dead nightlies and slow hooks:** permanently-red unmonitored nightly test
  workflows and local pre-commit test/slow-linter hooks (move formatting-only to
  pre-commit and rely on cloud CI static checks for lint/typecheck).

## Execute safely in phases

1. **Phase 1 — Immediate relief (one small PR).** Strip pre-commit hooks to
   format-only (`<1–2s`) and delete permanently-red unmonitored nightly
   workflows. Land this first for instant local relief.
2. **Phase 2 — Lock in the policy (one small PR).** Document the lean-core rule
   in the repository's contributing/CI policy so agents and contributors do not
   re-introduce deleted test sprawl next week.
3. **Phase 3 — Disjoint per-root cut PRs (parallel isolated worktrees).** Split
   deletions into one PR per root/package so PRs never conflict with each other
   and stay clean to review (watch forge PR file-list API limits on huge fixture
   roots).
   - **Pre-delete reference scan:** before removing files in a root, grep every
     CI workflow, package script, release-compat script, dead-code checker
     (such as `knip`), and repo layout/doc check for explicit test paths so zero
     required gates break.
   - **Clean up orphans:** remove orphaned test helpers, fixtures, and stale
     config entries in the same PR, then run full build, typecheck, lint,
     dead-code check, and every kept CI suite.
   - **Merge conflicts:** on delete/modify (`DU`) conflicts with concurrent PRs
     that edited a deleted test, keep the deletion unless the test belongs in
     the lean core.

## Verify and report honestly

Never inflate CI speedups by mixing local hook times or cold-cache runs with
steady-state PR CI runs.

- **Exact repo recount:** compare `git` trees before the first PR and after the
  final PR lands on `main`. Report strict test files, strict test LOC, fixtures
  and helpers deleted, and net lines removed per root and repo-wide. Confirm
  every preserved CI gate stayed green.
- **Separate the three timing surfaces:**
  1. **Local pre-commit hooks:** before p50/p90/max vs after (and bypass rate).
  2. **Retired nightly compute:** eliminated wall/runner minutes per night.
  3. **PR / branch CI:** compare steady-state runs *after* remote build caches
     re-warm (exclude the initial cold-cache window after workspace config
     edits). Report mean (noting any heavy-outlier cutoff), median, sample sizes
     (`n` before vs after), and per-step deltas such as `git checkout` and
     static checks. State small-sample or traffic-mix caveats clearly.

If asked for a post or chart, label every metric and sample size explicitly,
keep internal names, tickets, and private links out of public output, and wait
for user confirmation before publishing.
