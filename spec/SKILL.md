---
name: "spec"
description: "Spec-driven development: set up a project constitution in specs/, spec the next roadmap phase on a new branch (plan, requirements, validation), or validate and close out a finished phase."
---

# /spec: Spec-Driven Development

Three modes. Choose one from the request and from what is in `specs/`:

- **A. Constitution**: `specs/mission.md` is missing, or the user asks to set up or redo the constitution.
- **B. Next feature**: the constitution exists and the user wants the next phase, a new feature or a spec.
- **C. Close out**: the user says a phase is done, or asks to validate, finish or wrap up the current feature.

## Hard rules

1. **Ask before writing.** In modes A and B, ask **one** AskUserQuestion call that groups the questions listed for that mode, before you write anything to disk. Don't write a file, create a directory or make a branch-specific edit until the answers come back. If AskUserQuestion is unavailable, ask the same questions in plain text and wait.
2. **Pre-fill the options.** First read the repo: README, package manifests (package.json, pyproject.toml, go.mod and so on), existing `specs/`, recent git log and a few representative source files. Use what you find to give each question concrete options. Put the option you recommend first and add "(Recommended)" to it.
3. **Modes A and B write specs, not code.** Stop once the docs are written.
4. **Never merge, push or delete a branch** without the user's explicit go-ahead.

---

## Mode A: Constitution

### 1. Ask (one AskUserQuestion call, 4 questions)

1. **Mission**: who it's for and what problem it solves.
2. **Tech stack**: the main stack choices (options taken from detected dependencies, plus realistic alternatives).
3. **Roadmap**: how to slice the first work (e.g. "thin vertical slices, one user-visible capability per phase" vs "foundation first"), plus the MVP boundary.
4. **Standards**: the conventions to enforce. Offer "adopt the patterns detected in the repo" (summarise them in the option) vs common defaults for the stack. Use multiSelect if that helps.

### 2. Write `specs/`

**`specs/mission.md`**
```markdown
# Mission
## Problem
## Users
## What we're building (one paragraph)
## Non-goals
## Success looks like
```

**`specs/tech-stack.md`**
```markdown
# Tech Stack
| Layer | Choice | Why |
|-------|--------|-----|
## Constraints (hosting, budget, must-use / must-avoid)
```

**`specs/standards.md`**: short and enforceable. One line per rule, no essays.
```markdown
# Standards
## Naming
## Folder structure
## Error handling
## Testing (runner, where tests live, what must be tested)
## Git (branch names: feature/<slug>; commit style)
## Commands (lint, test, typecheck, run: exact commands)
```
The **Commands** section matters: validation in modes B and C runs these exact commands.

**`specs/roadmap.md`**: high-level implementation order in **very small phases**. Each phase:
- fits in one branch and one PR (roughly a day of work or less)
- leaves the app working and demoable
- depends only on earlier phases

```markdown
# Roadmap

## Phase 1: <short name>
- [ ] <one-line outcome>

## Phase 2: <short name>
- [ ] <one-line outcome>
```
If a phase has more than ~3 outcomes, split it. A phase is done only when **all** its boxes are `[x]`.

### 3. Finish

Show the phase list and ask whether to spec Phase 1.

---

## Mode B: Next feature

### 1. Find the phase

Read `specs/roadmap.md`. The next phase is the first one with an unchecked `[ ]` item. If a dated spec folder for that phase already exists, say so and ask whether to continue it or start fresh. Read `mission.md`, `tech-stack.md` and `standards.md`, since every decision must agree with them.

### 2. Make the branch

- Run `git status`. If the tree is dirty, stop and ask (stash, commit or carry on).
- Slug = kebab-case phase name (e.g. `user-auth`).
- `git checkout -b feature/<slug>` from the default branch (unless the user named another base or standards.md says otherwise).

### 3. Ask (one AskUserQuestion call, 3 questions)

1. **Scope** (for requirements.md): what's in and out for this phase.
2. **Key decision** (for plan.md): the main implementation choice, with options that fit tech-stack.md and standards.md.
3. **Done criteria** (for validation.md): how we prove it works (tests to add, manual checks, demo scenario).

### 4. Write `specs/YYYY-MM-DD-<slug>/`

Get the date with `date +%F`.

**`requirements.md`**
```markdown
# <Phase name>: Requirements
Roadmap phase: <Phase N: name>
## Context (why now; link to the mission)
## In scope
## Out of scope
## Decisions (choice, alternatives considered, reason)
## Open questions
```

**`plan.md`**: a series of **numbered task groups**, each small enough to commit on its own:
```markdown
# <Phase name>: Plan

## 1. <Task group>
- [ ] 1.1 ... (files: ...)
- [ ] 1.2 ...

## 2. <Task group>
- [ ] 2.1 ...
```
Order the groups so the app stays runnable after each one. Write tests alongside the code they cover, per standards.md.

**`validation.md`**: how we know it succeeded and can be merged:
```markdown
# <Phase name>: Validation
## Automated
- [ ] `<exact command from standards.md>` passes
- [ ] Tests exist for: ...
## Manual checks
- [ ] <step> → <expected result>
## Merge checklist
- [ ] All plan.md tasks checked
- [ ] Follows standards.md
- [ ] No conflict with mission.md / tech-stack.md
```

### 5. Consistency check

Before you finish, confirm that:
- every in-scope requirement has at least one plan task and one validation check
- nothing contradicts tech-stack.md or standards.md, or falls outside mission.md

Fix any gaps and mention them.

### 6. Hand off

Report the branch and the folder path. For the build itself:
- if `superpowers:executing-plans` (or `subagent-driven-development`) is available, offer to run it on `plan.md`
- otherwise offer to implement task group 1, ticking `plan.md` boxes as each task is finished

---

## Mode C: Close out a phase

### 1. Locate

Find the current feature folder: the newest `specs/YYYY-MM-DD-*` whose `requirements.md` names an open roadmap phase, and confirm you're on its `feature/<slug>` branch.

### 2. Verify with evidence

- **plan.md**: every box is `[x]`. If any are open, list them and stop.
- **Automated checks**: run each command listed in validation.md now and read the output. A check passes only on a fresh, successful run in this session, never on an earlier result or an assumption. If `superpowers:verification-before-completion` is available, follow it.
- **Manual checks**: run the ones you can (e.g. hit the endpoint, load the page). Ask the user to confirm the rest, listed step → expected result.
- **Merge checklist**: check each item against the diff (`git diff <base>...HEAD`).

Tick each validation.md box only as its evidence comes in.

### 3. Update the roadmap

Only when **every** validation.md box is `[x]`:
- mark that phase's items `[x]` in `specs/roadmap.md`
- commit the spec updates on the feature branch (`docs(specs): close out <slug>`)

If anything fails, leave the roadmap unchanged, report what failed with the output, and propose fixes.

### 4. Finish

Summarise: checks passed, anything the user confirmed by hand, and the roadmap phase closed. Then ask whether they want to open a PR, merge, or spec the next phase. Do none of these without a yes.