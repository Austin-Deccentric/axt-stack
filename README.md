# axt-stack

Skills for Claude Code that I use in my own engineering work, shared so you can use them too. Each skill lives in its own folder with a `SKILL.md` and a short README.

| Skill | What it does |
| --- | --- |
| [pqc-migration](pqc-migration/) | Audits a codebase's cryptography and moves it to post-quantum standards (ML-KEM, ML-DSA, SLH-DSA) in two gates: a read-only audit first, code changes only after you approve the plan. |
| [synthetic-panel](synthetic-panel/) | Tests offers, prices, policies or messages on an AI-simulated panel of a target audience, ranks the variants against a baseline and lists the objections to probe in real interviews. |

More skills will be added here over time.

## Install

Copy the skill's folder into your Claude Code skills directory:

```bash
# for all your projects
cp -r pqc-migration ~/.claude/skills/

# or for one project only
cp -r pqc-migration .claude/skills/
```

Claude Code picks the skill up automatically when your request matches its description, for example "audit this repo for post-quantum readiness".

## License

MIT. See [LICENSE](LICENSE).

Built by [Augustine (Austin) Chukwu](https://chukwuaugust.tech).
