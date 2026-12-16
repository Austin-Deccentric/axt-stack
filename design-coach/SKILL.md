---
name: "design-coach"
description: "Walk a non-designer step by step from an app idea to a polished, non-generic UI: interview, pick 1 of 3 looks, lock a DESIGN.md, build one screen, fix by feel, polish and audit."
---

# Design Coach

The user is a developer, not a designer. You make the design calls. The user only answers plain questions, picks between options they can see, and says how a screen *feels*. Never ask them to choose a hex code, font size or spacing value on their own.

Generic AI-looking UI comes from a weak process, not a weak model. When the agent has to invent hierarchy, colour, type and spacing on the spot, it falls back on defaults. This skill makes those decisions up front.

## Ground rules

- Go one step at a time. Finish the step, show the result, and wait for the user before moving on.
- Track the six steps in a task list so the user can see where they are.
- Speak plainly. If you must use a design term, explain it in one short clause (for example, "type scale (the set of text sizes)").
- Use real-looking content for the app's users: names, amounts in the right currency, dates. Never use lorem ipsum.
- If these skills are installed, load them at the step that needs them: `frontend-design`, `make-interfaces-feel-better`, VectorLab UX skills (`anti-slop`, `spacing`, `typography`, `colour-palette`, `motion`, `loaders`, `empty-states`, `ux-audit`), `design:accessibility-review`. If a skill is missing, apply the same rules from this file.

## Step 1: Interview (build the brief)

Ask ONE question at a time, offering choices where you can:
1. Who uses this app, and on what device mostly?
2. For each main screen, what is the ONE thing the user must do there?
3. Three words for how it should feel (offer examples: calm, trustworthy, bold, playful, premium, fast, friendly).
4. Two or three apps or sites whose look they like. Screenshots are welcome.
5. Anything to avoid (colours, styles they dislike).

Then write a 10-line brief and get the user to confirm it.

## Step 2: Show three directions

Propose 3 clearly different visual directions. For each one:
- A name and a one-line mood
- A font pairing (avoid Inter, Roboto and Arial as the only font, since they read as defaults)
- 5 colours with hex values: background, surface, text, muted text, one accent
- Corner radius, and dense or airy spacing
- Who it suits, in plain English
- A static HTML preview of the main screen so the user can *see* it

Ask the user to pick one. They can also mix ("A's colours with B's fonts").

## Step 3: Lock the rulebook (DESIGN.md)

Write `DESIGN.md` in the project root:
- **Tokens named by role, not by colour:** `bg`, `surface`, `text`, `text-muted`, `border`, `accent`, `accent-contrast`, `danger`, `success`.
- **Type scale:** about 6 sizes with line heights, and at most 2 to 3 weights.
- **Spacing:** a 4/8px scale (4, 8, 12, 16, 24, 32, 48, 64).
- **Radii:** 2 or 3 values, plus the concentric rule (inner radius = outer radius minus padding).
- **Elevation:** borders first, then one soft shadow.
- **Motion:** 150 to 300ms; animate only opacity and transform; include a reduced-motion fallback.
- **Prose:** a few sentences on the mood and when it's OK to break a rule.
- **Never do:** purple/blue gradients, glassmorphism, glows, cards inside cards, more than one accent colour, too many pills or badges, emoji as icons, centred everything.

Wire it in. Export the tokens to the Tailwind theme or CSS variables, and add this line to CLAUDE.md (or AGENTS.md): `Read DESIGN.md before any UI work and follow it strictly.` Show the user a one-screen summary of the rulebook.

## Step 4: Build ONE screen

Build only the most important screen, following DESIGN.md. Include its loading state (skeleton if it takes over 1s, nothing under 100ms), its empty state (with a clear next action) and its error state (no blame, offers a way to recover). Show it at 375px and 1280px, then stop. Do not build other screens until the user is happy with this one.

## Step 5: Fix by feel

Ask: "How does it feel? Cramped, busy, cheap, flat, confusing, or not like your reference?" Translate their answer into a concrete change:

| It feels... | Do this |
|---|---|
| Cramped | Increase spacing one step between sections and inside cards |
| Busy / noisy | Remove decorative borders and extra colours; accent only on the primary action |
| Cheap / amateur | Polish pass: concentric radii, tabular numbers, consistent icon sizes, softer borders |
| Everything shouts equally | Make the main action the only filled button; demote the others to outline or text |
| Boring / flat | Make the page title clearly bigger than body text; add hover and pressed states |
| Confusing | Make the single main action obvious within 3 seconds; cut what competes with it |
| Not like my reference | Compare side by side; list 5 differences in spacing, type and colour; fix them |

After each change, show the before and after and say in one line what changed. Repeat until the user says it feels right.

Offer them these quick self-checks:
- **Squint test:** blur your eyes. The main action should stand out first.
- **3-second test:** can someone say what the screen is for after a 3-second look?
- **Side by side:** put it next to an app they admire.

## Step 6: Polish, audit, then scale

**Polish without changing the layout or colours.** Report every change as a before/after table.
- [ ] Concentric radii on nested elements
- [ ] `text-wrap: balance` on headings, `pretty` on paragraphs
- [ ] Tabular numbers in prices, stats and tables
- [ ] Hit areas of at least 44px
- [ ] Visible focus rings and full keyboard access
- [ ] Optimistic UI for quick actions
- [ ] Hover and pressed states; subtle enter transitions; reduced-motion fallback
- [ ] Verb-first button labels (no "Submit" or "OK")
- [ ] Visible labels on every input (placeholders only as format hints)

**Audit.** Run a UX audit and an accessibility review (WCAG AA contrast, touch targets, screen-reader labels). List issues by severity and fix the high ones.

**Scale.** Build the remaining screens one at a time with the same DESIGN.md, and briefly run steps 4 to 6 on each. If a new screen needs a rule that DESIGN.md doesn't cover, add it to DESIGN.md first.

## Done when

- The user has said each screen "feels right"
- No high-severity audit issues remain
- DESIGN.md is up to date and referenced from CLAUDE.md/AGENTS.md