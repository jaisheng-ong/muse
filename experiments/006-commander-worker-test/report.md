# Report — Commander + worker vs strong model alone

**Date:** 2026-12-29
**Context:** Evaluating Orca (open-source desktop app for running
several AI coding agents side by side in isolated git worktrees) and
the commander + worker pattern, against a Cursor Pro plan where
parallel agents draw from the same usage pools. Before installing
anything, test whether the pattern itself saves usage inside Cursor.

## Hypothesis

A strong model as commander (break down work, delegate, review,
decide) plus a cheaper model as worker (repetitive volume work)
should reduce expensive-model usage, use each model for what it is
best at, and reduce context confusion versus one model doing
everything. Circulating claims suggest up to 80% cost reduction.

## Method

- Two matched tasks on a Vue + Vite portfolio site
  (`jaisheng-ong/jaisheng-ong.github.io`): unit tests for two similar
  model classes, `src/models/Profile.js` and
  `src/models/Category.js`, using Node's built-in `node:test`
  runner, no new dependencies.
- Commander + worker ran first, so the baseline run had the
  second-run advantage (it could copy the test pattern from the
  first file). This makes the test conservative against the
  commander + worker claim.
- Commander: Claude Opus 5.6. Worker: one Composer 2.5 subagent.
  The commander was instructed not to write test code itself, to
  show the worker spec for approval before delegating, to delegate
  to exactly one worker, to stop after two worker failures, and to
  review the result (run tests, check the diff, list fixes).
- Baseline: Claude Opus 5.6 alone, no subagents, same approval
  workflow (plan first, show code, wait for go-ahead).
- Recorded: Cursor Pro usage pools before/after each run, quality
  (tests pass, fixes needed), and human interventions.

## Run 1 — Commander + worker (Profile.js)

- Before: SpaceXSI Models 21% used, Other Models 1% used.
- The commander wrote a spec, the human approved it ("go"), and one
  Composer 2.5 worker created `tests/Profile.test.js`.
- Result: 7 tests, all pass with `node --test`, worker succeeded on
  its first try, no fixes needed by commander or worker.
- Commander review: reran tests (7 passed), confirmed only the one
  new file changed, confirmed fixture data was invented, and
  mutation-checked the tests by breaking `Profile.js` 7 different
  ways in a temporary copy — at least one test failed each time.
- Noted trade-off: the test hook adds a line to each source file it
  loads, so line numbers in `src/` error messages may be off by one.
- After: SpaceXSI Models 21% used, Other Models 2% used.

## Run 2 — Strong model alone (Category.js)

- Before: SpaceXSI Models 21% used, Other Models 2% used.
- Opus 5.6 added `tests/Category.test.js` directly.
- Result: 8 new tests; `node --test` passes all 15 tests across
  both files. `Category.js` unchanged, no new dependencies.
- After: SpaceXSI Models 21% used, Other Models 3% used.

## Analysis

- Expensive-pool cost: about 1% in both runs. No measurable saving.
- Cheap-pool cost: too small to move the rounded percentage in
  either run.
- Quality and human effort were equal: tests pass, no fixes, one
  approval each.
- Why no saving: the worker's work was nearly free, but the
  commander's fixed overhead (reading code, writing the spec,
  reviewing thoroughly) roughly equaled what the strong model would
  have spent just doing the small task itself.
- Rounding caveat: whole-percent dashboard numbers can hide a small
  difference (each "1%" is roughly 0.5–1.5%). They cannot hide an
  80% saving.
- Order caveat: the baseline ran second and reused the established
  test pattern, slightly favoring the baseline.

## Conclusion

Commander + worker does not save usage on small tasks inside one
Cursor Pro subscription. The pattern is not wrong; the task volume
was too small for the worker's cheapness to outweigh commander
overhead.

Expected to pay when:

- Worker volume is large (many files, long repetitive work), or
  several workers run in parallel on independent tasks.
- Workers draw on a different, cheaper or free pool — for example
  OpenCode (provider-agnostic open-source terminal agent) with free
  models or its Go subscription — coordinated by Orca across
  providers, instead of everything drawing on Cursor Pro.

Next step if pursued: a larger test where workers do real volume,
measuring the same pools. Nothing was installed for this experiment;
both test files were left uncommitted in the portfolio repo for the
owner to commit.
