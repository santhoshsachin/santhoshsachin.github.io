---
title: "Trying to kill my own developer tool idea across 50 real pull requests"
slug: "trying-to-kill-diffproof-50-pr-mutation-benchmark"
date: "2026-12-01"
kind: "Engineering"
tags: "Testing, Mutation Testing, Benchmarks, Python, TypeScript"
summary: "I tried to validate a diff-scoped mutation testing tool on 50 merged PRs from click, flask, starlette, hono, valibot, ufo, and h3. It caught a real JWT check gap in hono and a 400-status bug in h3, then failed its own 15% equivalent-mutant kill gate at 25%."
read_time: "7 min"
metric: "25.0% noise / 6.9s TS"
metric_label: "50-PR M0 benchmark on Linux x86_64"
metric_note: "Median end-to-end latency was 6.92s on TypeScript (Vitest) and 25.55s on Python (pytest), with 25.0% equivalent-mutant noise and 86.3% TS static-graph recall."
featured: "true"
---

AI coding agents made writing code and unit tests cheap, which moved the bottleneck to code review. In JetBrains' 2026 developer survey (n=29,000), 58% of regular AI users reported spending more time reviewing generated code and 42% spent more time rewriting it. Line coverage stopped helping because an agent can hit 100% line coverage with assertions that never check whether an auth guard or boundary condition actually works.

My first hypothesis looked clean on paper: build a local-first, polyglot, git-diff-scoped mutation testing CLI (`DiffProof`) that uses single-build mutant schemata and per-test coverage routing to verify changed lines in Python and TypeScript pull requests in under 90 seconds.

Instead of writing a production Rust binary first, I ran an adversarial M0 validation to try to kill the idea before investing months in it. The experiment worked. It caught real untested security and HTTP boundary code in major open-source repos, and it still forced a pivot by tripping two pre-registered kill gates.

## Four things the live competitor audit broke first

Before running a single benchmark, I checked the actual source code and open issues of every mutation testing tool in Python, TypeScript, Go, and Rust. Three assumptions from my initial research did not survive contact with live repositories:

1. **The name was already taken.** A public MIT repo named `muhzuhaib/diffproof` already existed on GitHub (created July 2026, six regex rules, zero stars).
2. **Python already has mutant schemata and per-test routing.** `boxed/mutmut` (v3.8 and v3.9) uses LibCST trampolines with per-test stats, and `mikelane/pytest-gremlins` (v1.15.0) already implements inline expression-level mutant schemata plus `coverage.py` line-to-test routing. Neither has zero-cold-start git-diff hunk scoping, though.
3. **TypeScript already has mutant schemata and runtime per-test routing.** `stryker-mutator/stryker-js` (v10.1.1) already ships `stryMutAct_9fa48` single-build schemata and `coverageAnalysis: "perTest"` by default. It lacks a native `--since` git-diff flag (that only exists in Stryker.NET), and its Vitest runner still hits worker-spawning and `pnpm` plugin bugs.
4. **Go and Rust are the actual empty space.** Every Go and Rust mutation tester I inspected (`go-gremlins/gremlins`, `sivchari/gomu`, `gtramontina/ooze`, `avito-tech/go-mutesting`, and `sourcefrog/cargo-mutants`) still recompiles per mutant and runs whole packages or crates.

## The 50-PR benchmark

I built a minimal Python and TypeScript M0 prototype using inline expression-level schemata (`((MUT) if _dp_mut(id) else (ORIG))` in Python `ast`, and `(__dp_mut(id) ? (MUT) : (ORIG))` via TypeScript 5.8's `ts.createSourceFile`, because TypeScript 7.0.2 dropped the legacy `ts.SyntaxKind` JS API). Keeping mutations inline avoids function-level trampolines, which is why `mutmut` v3 breaks on decorated Python functions (`#387`).

I pre-registered selection rules and pulled 50 recent merged PRs directly from `git log --first-parent` across 10 active repositories (`encode/httpx`, `encode/starlette`, `pallets/click`, `pallets/flask`, `Textualize/rich`, `honojs/hono`, `fabian-hiller/valibot`, `unjs/ufo`, `unjs/ofetch`, and `unjs/h3`). Every PR had to touch executable non-test code with at least two mutable behavioral AST nodes.

| Metric | Python (`pytest`) | TypeScript (`vitest`) | Pre-registered kill threshold |
| :--- | :--- | :--- | :--- |
| PRs executed cleanly | 8 / 25 (17 baseline/env drift) | 18 / 25 (7 baseline/env drift) | Reliable baseline |
| Mutants generated | 54 (44 killed, 5 survived, 4 uncovered, 1 unviable) | 69 (44 killed, 7 survived, 18 uncovered) | n/a |
| Schemata baseline breakages | 0 / 8 | 0 / 18 | Must not break clean runs |
| Median end-to-end latency | **25.55 s** (p95: 29.88 s) | **6.92 s** (p95: 51.90 s) | > 120 s |
| Test-selection recall vs. full suite | **100.0%** (0 missed kills) | **86.3%** (7 missed kills) | High recall required |
| Equivalent-mutant noise (manual) | **20.0%** (1 / 5) | **28.6%** (2 / 7) | **> 15% (FAILED: 25.0% combined)** |

## Real gaps the prototype caught

Across the 12 surviving mutants, 9 pointed to real, reproducible test gaps in widely used libraries:

- **`honojs/hono#5639` (`src/utils/jwt/jwt.ts:230`):** Inverting `if (!isTokenHeader(header, verifyOpts.typ))` to `if (Boolean(isTokenHeader(header, verifyOpts.typ)))` inside `verifyWithJwks` still passed the entire Node test suite.
- **`unjs/h3#1608` (`src/utils/internal/staged-headers.ts`):** Four separate mutations survived in one PR. Changing `res.status >= 400` to `res.status > 400` passed because tests checked 404 and 500 responses, never `400 Bad Request`. Flipping `name === "set-cookie"` to `!==` and flipping `trimmed && !known.has(...)` to `||` in `appendVary` also passed.
- **`pallets/click#3866` and `#3877` (`src/click/core.py:116-123`):** Four mutations inside `_outside_click_stacklevel` survived, including `while frame is not None:` mutated to `while frame is None:`. Click's tests verified the warning text, never the warning's caller `stacklevel`.

## Why it still failed its kill gates

Even with a narrow operator set that skipped logs, comments, strings, asserts, and type annotations, **3 of the 12 surviving mutants (25.0%) were semantically equivalent noise**:

1. **`pallets/click#3876` (`src/click/utils.py:93`):** Mutating `max_length < len("...")` to `<=` changed nothing because when `max_length == 3`, `textwrap.shorten(text, width=3, placeholder="...")` on the next line returns `"..."` anyway.
2. **`fabian-hiller/valibot#1634` (`_isIsbn13.ts:14`):** Mutating `charCode < 48 || charCode > 57` to `&&` survived because the caller's regex already stripped non-digits before calling the internal helper.
3. **`unjs/ufo#218` (`src/utils.ts:328`):** Mutating `if (!i || i === "/") continue;` to `&&` survived because the inner `i.split("/")` loop four lines down already skips empty segments. Line 328 is purely a fast path.

A pure syntax mutator cannot see those equivalences, and 25% noise is high enough to make developers mute a CI gate just like they mute noisy LLM review bots.

TypeScript test selection failed a second gate. Using `vitest related` (static ESM import graph) missed 7 killable mutants across 4 `honojs/hono` PRs (`86.3%` recall) because tests reached those modules through indirect or dynamic paths. Python's `coverage.py` file-level routing hit `100.0%` recall (`0` missed kills), but only after fixing two real-world traps: editable installs (`pip install -e`) recording paths outside git worktrees, and `pytest-cov --cov-context=test` stripping parameterized `[param]` suffixes from node IDs.

## Head-to-head runs against existing tools

Running existing tools on the exact same commits showed why people still complain about them in 2026:

- On `pallets/click#3910`, M0 finished in `~25s`. `pytest-gremlins v1.15.0` timed out at `120s` because it mutated all of `core.py` instead of the diff hunk. `mutmut` v3 crashed during stats collection (`rc=1`, hitting open issue `#485`).
- On `pallets/flask#6096`, M0 ran in `6.6s` vs. `19.8s` for whole-file `pytest-gremlins`, while `mutmut` v3 crashed on filter matching.
- On `unjs/ufo#313` and `unjs/ofetch#520`, M0 ran in `5.1s` and `4.7s`. `StrykerJS v10.1.1` crashed on both (`child-process-proxy-worker.js`) under `pnpm`'s isolated `node_modules`, both externally and when installed locally via `pnpm add -D`.

## The verdict: pivot, do not build as scoped

Building a standalone Python and TypeScript mutation engine from scratch is the wrong move. Incumbents already own schemata and runtime coverage routing in both languages, static import selection fails recall in TypeScript, and raw syntax mutation hits 25% equivalent-mutant noise.

The smallest defensible pivot is narrow:

1. Move the engine target to **Go and Rust**, where zero tools implement single-build mutant schemata or per-test coverage routing and per-mutant recompilation is a real 5x to 20x wall.
2. Add an explicit **equivalent-mutant suppression pass** before reporting survivors, targeting under 10% noise on real diffs.
3. Run 10 interviews with Go and Rust maintainers using real surviving-mutant output before writing production code.

Spending one evening trying to kill the idea saved months of building the wrong tool in the wrong languages.
