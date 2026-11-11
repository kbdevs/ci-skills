<h1 align="center">ci-skills</h1>

<p align="center">
  An agent skill that makes your CI faster without cutting coverage,<br>
  and proves it with before and after numbers.
</p>

<p align="center">
  <img src="docs/ci-improvements.png" alt="CI is up to 97% faster. Before and after bars for eight CI steps, from memory tests at 8m10s to 4m24s down to an image scan at 77s to 2s." width="820">
</p>

<p align="center"><sub>Results from using this skill on one team's CI. Read <a href="#what-the-numbers-mean">what the numbers mean</a> before you quote them.</sub></p>

## What it is

[`ci-improve`](skills/ci-improve/SKILL.md) is a skill for a coding agent. It traces a real CI run, finds the slow path, removes repeated work, keeps every test and gate, and proves the change with before and after numbers.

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
1. Use gh to pull the last 150 runs of the main workflow and split each job's time into queue wait, setup, and the task itself. List the 5 slowest jobs.
2. For each one, say what repeated or avoidable work causes the time, which file and line to change, and roughly what it would save.
3. List separately anything that costs more money or runs fewer tests, so I can decide.
Report first. Do not change anything.
```

When you do change something, the skill asks the agent to measure the same thing before and after, keep the raw samples, and report elapsed time and total runner time side by side, because splitting a job into shards makes CI finish sooner but can use a little more compute.

## What it covers

- **Baseline.** Trace one run from its trigger to its last required check. Separate queue wait, setup, test time, critical-path time and summed runner time.
- **Causes it looks for.** Work done twice, tests that don't depend on the change, runners or tools set up for work the plan skips, serial work that could run in parallel, shards balanced by guesswork, caches whose keys miss an input.
- **Guardrails.** Unknown or unparseable changes run the full suite. Moving or deleting a required suite needs the owner's go-ahead. A retry is not a fix. A raised time budget is a tradeoff, not a speedup.
- **Proof.** Same source and runner class where possible, every difference listed when not, samples kept, noise measured before claiming a win.
- **Delivery.** An evidence table with units, sample size and limits. Savings from different steps are never added together.

## What the numbers mean

The chart above comes from one team's CI. Treat it as an example of the method, not a benchmark.

- Each result is one run before and one after, on different merge trees.
- The rows measure different parts of CI. They are not additive and are not one pipeline number.
- Sharding finishes sooner but uses a little more runner time (web tests: about 3% more).
- The two "local" rows were measured on a laptop, not in hosted CI.

## Layout

```text
skills/
  ci-improve/
    SKILL.md
docs/                     # the image used in this README
```

## License

[MIT](LICENSE)
