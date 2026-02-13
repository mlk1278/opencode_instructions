---
description: 'Analyze test quality across 5 dimensions (determinism, isolation, maintainability, coverage, performance) and produce a scored report with actionable fixes. Optional: /test-review {path}'
---

# Test Quality Review

Review test files and score them against 5 weighted quality dimensions. Scope: $ARGUMENTS (default: entire project).

## Step 1: Discover Test Files

Search the project (or `$ARGUMENTS` path) for: `**/*.spec.*`, `**/*.test.*`, `**/__tests__/**`, `**/tests/**`, `**/e2e/**`, `**/*_test.go`, `**/test_*.py`. Exclude `node_modules/`, `vendor/`, `dist/`, `.next/`, `build/`, `coverage/`. If zero found, report and stop.

## Step 2: Analyze Each File

Read every test file. Score each dimension starting at 100, deducting per violation. Severity penalties: **HIGH = -10, MEDIUM = -5, LOW = -2**.

### D1: Determinism (25%)
- **HIGH** Unseeded randomness -- `Math.random()`, `random.choice`, `rand()` without seed
- **HIGH** Wall-clock dependence -- `Date.now()`, `new Date()`, `time.time()` not mocked
- **HIGH** Unmocked HTTP calls -- `fetch`, `axios`, `http.get` without visible mock/stub
- **MED** Hard waits / sleeps -- `sleep()`, `setTimeout` as timing control in assertions
- **MED** Flaky retry loops -- polling with no max-iteration guard

### D2: Isolation (25%)
- **HIGH** Shared mutable state -- module-level variables mutated across tests
- **HIGH** Test order dependence -- test references result/side-effect of prior test
- **MED** Missing setup/teardown -- resources created but never cleaned up
- **MED** Shared file/DB handles -- connection reused across tests without reset
- **MED** Global monkey-patching -- global prototype/module patched without restore

### D3: Maintainability (20%)
- **MED** Test over 100 lines -- single `it`/`test`/`def test_` block exceeds 100 lines
- **MED** Duplicated logic -- copy-pasted assertion blocks across tests
- **LOW** Unclear name -- name does not describe behavior (`test1`, `works`)
- **LOW** No logical grouping -- missing `describe`/`context`/class grouping
- **LOW** Magic values -- hard-coded literals with no explanatory name

### D4: Coverage (15%)
- **HIGH** Untested critical path -- public function/endpoint with no test
- **HIGH** Assertion-free test -- test runs code but never asserts
- **MED** Missing error scenario -- no test for expected failure modes
- **MED** Only happy path -- all tests assume success input
- **LOW** Missing edge case -- boundary values (0, null, empty, max) untested

### D5: Performance (15%)
- **MED** Forced serial execution -- tests serialized without justification
- **MED** Heavy per-test setup -- expensive work repeated per test instead of shared
- **LOW** Unnecessary I/O -- disk/network I/O where in-memory alternative exists
- **LOW** Large fixture files -- fixture data over 1 MB loaded per test
- **LOW** No parallelism config -- runner set to `--runInBand` / concurrency=1 without reason

## Step 3: Score

1. Clamp each dimension to 0-100.
2. Overall = `(D1 * 0.25) + (D2 * 0.25) + (D3 * 0.20) + (D4 * 0.15) + (D5 * 0.15)`
3. Grade: **A** 90+, **B** 80+, **C** 70+, **D** 60+, **F** <60

## Step 4: Output Report

```
## Test Quality Report

**Scope:** {path or "entire project"}
**Files analyzed:** {count}
**Overall score:** {score}/100 ({grade})

### Dimension Scores

| Dimension       | Weight | Score | Grade |
|-----------------|--------|-------|-------|
| Determinism     | 25%    | XX    | X     |
| Isolation       | 25%    | XX    | X     |
| Maintainability | 20%    | XX    | X     |
| Coverage        | 15%    | XX    | X     |
| Performance     | 15%    | XX    | X     |

### Violations ({total count})

> HIGH first, then MEDIUM, then LOW.

| # | File:Line | Dimension | Violation | Severity |
|---|-----------|-----------|-----------|----------|
| 1 | path/to/file:42 | Determinism | Unmocked HTTP calls | HIGH |
| ...

### Top 5 Recommendations

1. **{action}** -- {file, why, what to change} (fixes N violations, +X pts)
2. ...
```

## Rules

- **Read-only.** Do NOT modify any files.
- Cite file, line number, and offending snippet for every violation.
- Score 100 for any dimension with zero violations.
- Recommendations must be actionable: name the file, the fix, and expected point gain.
