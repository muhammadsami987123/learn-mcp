# Step 00 notes: Are You Ready? Readiness Check

## Tool versions

- `node`: v24.18.0 (below the 24.22.1 that step 00 asks for; upgrade before step 01 so the MCP Inspector starts)
- `npm`: 11.16.0
- `git`: git version 2.50.1.windows.1
- `npx cf`: 1.4.0

## The seven checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Yes | — |
| 2. The terminal | Yes | — |
| 3. Reading TypeScript | Yes | — |
| 4. HTTP, JSON and APIs | Yes | — |
| 5. SQL basics | Yes | — |
| 6. Keeping secrets safe | Yes | — |
| 7. Working with Claude in a Claude project | Yes | — |

## Skill self-tests

- `work-checker` (`scripts/check.py selftest`): 35 of 38 tests passed on Windows. Failed: `--run reports a passing typecheck`, `a saved report carries a valid seal`, `a review below the seal doesn't count as an edit`.
- `practice-questions` (`scripts/practice.py selftest`): crashed with `FileNotFoundError` on a temporary file path.
- Re-run both self-tests on another machine or shell and fix before trusting the code half.

## Reflection

- What I learned: The seven skills every later step assumes, and where the book teaches each one.
- What was hard, and how I got past it: The self-tests failed on Windows, so I recorded the failures and will re-run them in another environment.
- What I will learn next on my own: How to build my first remote MCP server on Cloudflare in step 01.
