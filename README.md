# axt-stack

Skills for Claude Code that I use in my own engineering work, shared so you can use them too. Each skill lives in its own folder with a `SKILL.md` and a short README.

| Skill | What it does |
| --- | --- |
| [pqc-migration](pqc-migration/) | Audits a codebase's cryptography and moves it to post-quantum standards (ML-KEM, ML-DSA, SLH-DSA) in two gates: a read-only audit first, code changes only after you approve the plan. |
| [humanizer-plus](humanizer-plus/) | Rewrites AI-sounding text so it reads like the writer. Adds story-shape checks for posts and application stories (stated lesson, tidy ending, straight timeline, feelings shown only through the body, no reader or named sources) to [blader/humanizer](https://github.com/blader/humanizer). |
| [spec](spec/) | Spec-driven development in three modes: writes a project constitution (mission, tech stack, standards, roadmap of small phases), specs the next phase on its own branch (requirements, plan, validation), and closes a phase out only when every validation check passes. |
| [synthetic-panel](synthetic-panel/) | Tests offers, prices, policies or messages on an AI-simulated panel of a target audience, ranks the variants against a baseline and lists the objections to probe in real interviews. |
| [design-coach](design-coach/) | Coaches a non-designer from app idea to a polished, non-generic UI: interviews you, shows three looks to pick from, locks a `DESIGN.md`, builds one screen, fixes it by how it feels, then polishes and audits. |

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

MIT. See [LICENSE](LICENSE). humanizer-plus is adapted from blader/humanizer and keeps its original MIT license in [humanizer-plus/LICENSE](humanizer-plus/LICENSE).

Built by [Augustine (Austin) Chukwu](https://chukwuaugust.tech).
