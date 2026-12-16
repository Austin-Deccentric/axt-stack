# design-coach

A Claude Code skill that coaches a developer who isn't a designer from an app idea to a polished UI that doesn't look AI-generated. Claude makes the design calls. You answer plain questions, pick between looks you can see, and say how a screen feels.

## Why

Coding agents produce generic UI when they have to invent colour, type, spacing and hierarchy on the spot, because they fall back on the most common patterns. This skill makes those decisions up front and writes them into a `DESIGN.md` that every later screen follows.

## How it works

Run `/design-coach` in a project. It moves through six steps, one at a time, and waits for you after each.

1. **Interview.** Asks one plain question at a time (users, the main action per screen, three feel words, apps you like) and writes a 10-line brief.
2. **Three directions.** Shows three different looks as HTML previews, each with fonts, colours and who it suits. You pick one or mix them.
3. **Rulebook.** Writes `DESIGN.md` with role-named tokens, type scale, 8px spacing, radii, motion and a "never do" list, exports the tokens to Tailwind or CSS variables, and points `CLAUDE.md` at it.
4. **One screen.** Builds only the most important screen, with loading, empty and error states, at 375px and 1280px, then stops.
5. **Fix by feel.** You say "cramped", "busy", "cheap", "flat" or "confusing", and it maps each word to a concrete change and shows before and after.
6. **Polish, audit, scale.** Runs a polish checklist and a UX and accessibility audit, then builds the remaining screens one at a time against the same `DESIGN.md`.

## Works well with

If you have them installed, it loads Anthropic's `frontend-design`, [make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better) and the VectorLab UX skills at the step that needs them. Without them, it applies the same rules from its own file.

## Install

```bash
cp -r design-coach ~/.claude/skills/
```

Then run `/design-coach`, or ask Claude Code to "help me design this app, I'm not a designer".
