# spec

A Claude Code skill for spec-driven development. It keeps a small set of markdown specs in your repo so the agent agrees with you on what to build before it writes any code, and proves the work is done before a phase is closed.

## Why

Coding agents drift when the plan lives only in chat history. Writing the mission, stack, standards and roadmap down once, then writing a short spec for each small phase, gives every session the same context and gives you a review point before code and a clear test before merge.

## How it works

Run `/spec` and it picks one of three modes from what is already in `specs/`.

1. **Constitution** (no `specs/` yet). Reads the repo, asks four grouped questions with pre-filled options, then writes `mission.md`, `tech-stack.md`, `standards.md` and `roadmap.md`. The roadmap is split into very small phases, each one branch and one PR.
2. **Next feature** (`/spec next`). Finds the first unchecked roadmap phase, creates `feature/<slug>`, asks three grouped questions, then writes `specs/YYYY-MM-DD-<slug>/` with `requirements.md` (scope and decisions), `plan.md` (numbered task groups) and `validation.md` (how to know it can merge). It checks that every requirement has a task and a check, and that nothing conflicts with the constitution.
3. **Close out** (`/spec done`). Re-runs every check in `validation.md`, ticks boxes only on fresh evidence, and marks the roadmap phase done only when everything passes.

Nothing is written to disk before you answer the questions, and nothing is merged or pushed without your go-ahead.

```
specs/
├── mission.md
├── tech-stack.md
├── standards.md
├── roadmap.md
└── 2026-12-15-user-auth/
    ├── requirements.md
    ├── plan.md
    └── validation.md
```

## Works well with

If you have [Superpowers](https://github.com/obra/superpowers) installed, `/spec next` offers `executing-plans` to build from `plan.md`, and `/spec done` follows `verification-before-completion`. Without it, the skill offers to implement the task groups itself.

## Install

```bash
cp -r spec ~/.claude/skills/
```

Then run `/spec` in a project, or ask Claude Code to "spec the next phase on the roadmap".
