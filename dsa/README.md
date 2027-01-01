# dsa

One file per day: `YYYY-MM-DD-<topic>.py`. Each file has the problems solved, the time taken,
and tests, so `uv run pytest dsa` runs everything.

How I practise
- NeetCode 150 order, one or two patterns per week (plan is in `plans/`).
- 25-minute cap per problem. If stuck: read the solution, close it, re-implement from memory, log why I missed it below.
- Re-solve after 3 days and after 2 weeks (re-solves go in the same day's file, marked `# re-solve`).
- Talk aloud while solving, even alone.

Mistake journal
| Date | Problem | Why I missed it | Pattern to remember |
|---|---|---|---|
| 2027-01-01 | Two Sum | wrote brute force first, 9 min | "target - x in seen" — hash map, one pass |
