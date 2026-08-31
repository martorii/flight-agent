# CLAUDE.md

Project guidance for Claude Code. Read this before touching anything.

## What this is

A LangGraph agent that searches and books flights. Postgres for storage,
FastAPI for the API, React for the chat UI, LangSmith for tracing and evals.

This is a **learning project**. Clarity beats cleverness. If there's a simple
version and a sophisticated version, write the simple one.

## Working agreement — important

Implementation follows `IMPLEMENTATION_PLAN.md`, which is broken into
milestones and numbered steps.

- **Work on one step at a time.** Do not start the next step until the current
  one is green and the user has explicitly approved it.
- If a step turns out larger than it looked, say so and propose a split rather
  than pushing through.
- Do not implement things from later milestones "while you're in there."
- The out-of-scope list in the plan (§0) is binding. Auth, payments,
  cancellations, multi-city, session persistence — not in v1.

## Commands

```bash
make check    # ruff check + ruff format --check + mypy + pytest — the gate
make lint     # ruff only
make types    # mypy only
make test     # pytest only
make up       # docker compose up
make seed     # seed dummy flights
make eval     # LangSmith eval suite — COSTS MONEY, never run unprompted
```

A step is done when `make check` is green. Run it before claiming completion.

## Architecture rules

Hexagonal / ports-and-adapters. These are not negotiable:

- `domain/` imports **nothing** outside the standard library. No SQLAlchemy,
  no Pydantic, no LangChain.
- `ports/` holds Protocols only. No implementations.
- `adapters/` holds all framework code. Adapters depend on ports, never on
  each other.
- **Agent tools call ports, never a DB session directly.** This is what lets
  evals swap in fake repos.
- Never call `datetime.now()`. Inject the `Clock` port. Tests and evals use
  `FrozenClock`.

## Conventions

- Python 3.12, `src/` layout.
- mypy is **strict**. No untyped defs. If a `# type: ignore` is unavoidable
  (usually LangChain), narrow it and add a comment saying why.
- Ruff line length 100. Let `ruff format` decide formatting; don't hand-format.
- SQLAlchemy 2.x style — `Mapped[...]` / `mapped_column`, no legacy Query API.
- Domain errors are real exception types in `domain/errors.py`. Tools translate
  them into short, agent-readable strings. Never leak a traceback to the model.
- Tests: `unit` (no I/O), `integration` (real Postgres via testcontainers),
  `eval` (hits the LLM — excluded from `make check`).

## Things that are easy to get wrong

- **Seat booking must lock.** `SELECT … FOR UPDATE` on the flight row, plus the
  `seats_left >= 0` check constraint as a backstop. Don't "optimise" either away.
- **The API is stateless.** The client sends full history; the server stores no
  sessions. Don't add a checkpointer.
- **SSE cannot use `EventSource`.** It's a POST with a body, so the frontend
  uses `fetch()` + `ReadableStream`.
- **Tool args never reach the browser.** The server maps tool events to short
  labels ("Searching flights…"). Raw args and raw results stay server-side.
- **Migrations are reviewed by hand.** Autogenerate, then read the diff before
  committing.

## Agent behaviour

The system prompt must enforce: never call `book_flight` without explicit user
confirmation of a specific flight. Milestone 8's evals assert the *absence* of
that tool call. Expect to iterate on the prompt — that iteration is the point,
not a failure.

## Secrets

`ANTHROPIC_API_KEY` and `LANGSMITH_API_KEY` live in `.env`, which is gitignored.
`.env.example` holds the key names with empty values. Never write a real key
into compose files, source, or tests.

## Commits

One commit per approved step: `M<milestone>.<step>: <summary>`.
Example: `M2.4: booking repository with row locking`.
