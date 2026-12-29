# Experiment 006 — Commander + worker vs strong model alone

**Date:** 2026-12-29

## Question

Does a commander + worker setup save usage on a Cursor Pro plan?
The idea: a strong model acts as commander (plans, delegates,
reviews, decides) while a cheaper model does the repetitive volume
work. Claims circulating online suggest savings of up to 80%.

## Setup

Two similar small tasks on a Vue + Vite portfolio site, run in Cursor:

1. **Commander + worker (run first):** Claude Opus 5.6 as commander,
   one Composer 2.5 subagent as worker. Task: write unit tests for
   `src/models/Profile.js` with Node's built-in test runner
   (`node:test`), no new dependencies. The commander wrote the worker
   spec, delegated, and reviewed; it did not write the test code.
2. **Strong model alone (run second):** Claude Opus 5.6, no
   subagents. Task: write unit tests for `src/models/Category.js`,
   same rules.

Usage was recorded from the Cursor Pro plan dashboard before and
after each run. The plan has two pools: "SpaceXSI Models" (Cursor
Grok and Composer) and "Other Models" (third-party models such as
Claude).

## Results

| Run | SpaceXSI pool | Other Models pool | Quality |
| --- | ------------- | ----------------- | ------- |
| Commander + worker | 21% → 21% | 1% → 2% | 7 tests pass, worker first try, no fixes |
| Strong model alone | 21% → 21% | 2% → 3% | 8 tests pass, no fixes |

Both runs needed only one approval from the human. Quality was equal.

## Conclusion

No usage saving at this scale. Both ways cost about 1% of the
expensive pool. The worker was almost free, but the commander's
overhead — reading the code, writing the spec, reviewing (including
checking the tests catch bugs by breaking the source 7 ways in a
copy) — ate the saving.

Caveats:

- Dashboard numbers are rounded to whole percents, so a small saving
  could hide in the rounding. A large saving (like 80%) is ruled out.
- The alone run went second and could copy the test pattern from the
  first run's file, making its job slightly easier.

## What would change the answer

Commander + worker should pay when the worker's volume is large
(many files, long repetitive work, several workers in parallel), so
the commander's fixed overhead is small by comparison — or when the
worker is truly free (for example free models in OpenCode, a
provider-agnostic terminal agent) instead of drawing on the same
subscription. Orca, a desktop app for running several coding agents
side by side in isolated git worktrees, is the natural tool for that
larger, cross-provider version.

For normal small tasks in Cursor: strong model alone. Simpler, same
cost.

Full detail in [report.md](report.md).
