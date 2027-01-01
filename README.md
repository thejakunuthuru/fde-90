# fde-90

90 days (1 Jan – 31 Mar 2027) of preparation for Forward Deployed Engineer roles, in public.

I'm a GenAI/Python developer in Bengaluru. My day job is a multi-agent assistant
(LangGraph, MCP, observability) in banking. This repo is the log of turning that
experience into something I can show, explain and interview with.

## What's here
- `log/` — one entry per day: what I did, what I learned, what I'm stuck on
- `dsa/` — coding practice, one file per day, timings in the header
- `katas/` — weekly 60-minute practical exercises (parsers, rate limiters, async clients, mini-RAG, SQL)
- `notes/` — concept notes written so a customer could follow them
- `plans/` — the weekly plan and Friday review

## Projects (separate repos)
- P1 advisor-copilot — January
- P2 intake-pipeline — February
- P3 enterprise-agent-kit — March

## Rules
- Every day: 1 commit, 1 post, 2-minute teach-back, Anki
- No new course until the current project is public
- Nothing from my employer: patterns and lessons only

## Running the practice files
```bash
uv sync
uv run pytest dsa katas        # every problem/kata file carries its own tests
uv run ruff check .
```

Progress: Day 1/90 · Problems: 3 · Katas: 0 · Projects shipped: 0
