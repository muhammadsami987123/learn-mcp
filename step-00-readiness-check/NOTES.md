# Step 00 notes: Are You Ready? Readiness Check

Name: Muhammad Sami

## Tool versions

- `node`: v26.15.1
- `npm`: 11.21.3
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

- `work-checker` (`scripts/check.py selftest`): 38 of 38 tests passed on Windows (after fixing CRLF/UTF-8 reading of saved reports and `npm` resolution).
- `practice-questions` (`scripts/practice.py selftest`): 37 of 37 tests passed on Windows (after fixing `answers_file` for backslash paths and UTF-8 file writes).

## Reflection

- What I learned: The seven skills every later step assumes, and where the book teaches each one.
- What was hard, and how I got past it: The self-tests failed on Windows, so I fixed the path and encoding bugs and both now pass.
- What I will learn next on my own: How to build my first remote MCP server on Cloudflare in step 01.
