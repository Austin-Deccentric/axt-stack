# humanizer-plus

A Claude Code skill that rewrites AI-sounding text so it reads like the writer, without changing what it says. It is [blader/humanizer](https://github.com/blader/humanizer) v4.0.0 with one section added: checks for how a story is built, for posts and application stories that tell what happened.

## Why

Sentence-level cleanup removes stock words, dashes and one-line closers, but a LinkedIn post or a cover-letter story can still read as generated because of its shape: it ends on a stated lesson, ties up every loose end, runs in strict order, and shows feelings only through a racing heart. Section G catches those.

## What section G adds

| Pattern | What it flags |
| --- | --- |
| 27. The lesson said out loud | A closing line that names what the story taught after the example already showed it |
| 28. The tidy ending | Every problem solved and calm acceptance in the last paragraph |
| 29. Feelings shown only through the body or the room | A dropped stomach or stale coffee where one plain sentence would name the feeling |
| 30. One straight timeline | Every event in strict order with no jump, step back or held reveal |
| 31. No reader, no named sources | No "you" anywhere, and "a popular article" with nothing named |

Patterns 27, 30 and 31 are weak alone: they need other tells in the same passage before the skill acts on them.

## Guardrails

- Never invents a loose end, a flashback or a source the original does not give. If a source is vague, it flags it for the writer.
- Keeps the writer's own decision in application stories (STAR answers, cover letters), where it is expected.
- Never ends a post on a question to the reader.
- Leaves fiction-only habits (dream sequences, subplots, dialogue debates) alone.

## Evidence and limits

Section G draws on StoryScope ([arXiv:2604.03136](https://arxiv.org/abs/2604.03136)), which compared about 5,000-word AI stories with human short stories from published anthologies. It did not test posts or application copy, and people writing posts state lessons and tie up endings more often than published authors do, so treat one hit as a reason to look closer, not as proof.

## Install

```bash
cp -r humanizer-plus ~/.claude/skills/
```

Then ask Claude Code something like "humanize this LinkedIn post". If you also have the original humanizer installed, remove it so the two don't compete for the same requests.

## License

MIT, copyright (c) 2025 Siqi Chen. See [LICENSE](LICENSE).
