# SELMA

> A learning operating system. Pick any subject. Become non-trivially good at it in 6 weeks. Repeat for life.

SELMA is not a course, a tracker, or a notes app. It is a **routine** — a daily 90-minute protocol and a weekly synthesis loop — codified into templates and a small CLI that forces the behaviors compounding requires.

The goal is asymmetric leverage: while others *consume*, you *encode and apply*. After 12 months of disciplined sprints, you will have working command of 6–8 substantive domains. That is the moat.

---

## The 90-Minute Daily Loop

| Phase     | Time   | What you actually do                                                  |
|-----------|--------|-----------------------------------------------------------------------|
| PRIME     | 5 min  | Re-answer yesterday's open question. Drill 5 flashcards.              |
| EXPOSE    | 50 min | Active intake from 3 source types. No passive reading.                |
| ENCODE    | 20 min | Generate 3–5 flashcards. Write a 150-word explainer in your own words.|
| APPLY     | 10 min | Use the concept today. Real conversation. Real analysis. Real output. |
| CLOSE     | 5 min  | Log the session. Write tomorrow's seed question.                      |

That's it. Five phases, one timer, every day.

---

## The Weekly Loop (Sunday, 60 min)

1. Re-read every daily log from the week.
2. Update your subject **map** (the topology of what you now know).
3. Write a 300-word "What I now understand" memo.
4. Pick next week's focus question.

---

## The 6-Week Sprint

One subject. Six weeks. Ends with a **public artifact**: a written explainer, a recorded talk, a working prototype, a decision framework. No artifact = sprint did not happen.

After the sprint: ship it, take a 1-week pause, pick the next subject.

---

## Quick Start

```bash
# 1. Make the CLI executable and put it on your PATH
chmod +x bin/selma
export PATH="$PWD/bin:$PATH"

# 2. Start your first sprint
selma init "supply-chain-management"

# 3. Define the sprint (what you will produce, who you will teach it to)
selma scope supply-chain-management

# 4. Run today's 90-minute session
selma session supply-chain-management

# 5. End of week — synthesize
selma review supply-chain-management
```

---

## Documentation

- [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md) — The full protocol. Read this first.
- [`docs/PRINCIPLES.md`](docs/PRINCIPLES.md) — The 7 principles the system is built on.
- [`docs/DAILY-ROUTINE.md`](docs/DAILY-ROUTINE.md) — Hour-by-hour breakdown, including before/after rituals.
- [`docs/ANTI-PATTERNS.md`](docs/ANTI-PATTERNS.md) — Behaviors that feel productive and aren't.
- [`docs/METRICS.md`](docs/METRICS.md) — How to know you're actually getting better.

---

## Repository Layout

```
selma/
├── README.md
├── docs/                     # The methodology
├── templates/                # Markdown templates for every artifact
├── bin/selma                 # The CLI
└── subjects/                 # One folder per sprint (created on `selma init`)
    └── <subject>/
        ├── 00-scope.md
        ├── daily/
        ├── flashcards.md
        ├── weekly-reviews/
        └── final-artifact.md
```

---

## The One Rule

If you skip ENCODE and APPLY, you did not learn. You consumed. There is no shortcut.
