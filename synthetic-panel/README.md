# synthetic-panel

A Claude Code skill that tests offers, prices, policies, features or messages on an AI-simulated panel of a target audience. It ranks the variants against a baseline and lists what holds people back, so you know what to probe before you talk to real people.

## Why

Interviews are slow and you can only test a few ideas in each one. A simulated panel lets you try many variants in an afternoon, drop the weak ones, and walk into real interviews with a short list and the objections you expect to hear.

## How it works

The method follows Semantic Similarity Rating (SSR) from Maier et al. 2025, ["LLMs Reproduce Human Purchase Intent via Semantic Similarity Elicitation of Likert Ratings"](https://arxiv.org/abs/2510.08338).

1. **Frame the test.** Audiences, the question, the baseline, one-lever-at-a-time variants, and anything that is off the table.
2. **Build the pieces.** Weighted persona traits, variant texts with plain-English names and terms, and anchor statements. Starter files are in `templates/`.
3. **Run the panel.** A small model plays each person and answers in their own words; a separate call scores each answer from 1 to 5. Every call is cached, so re-runs are free.
4. **Analyse.** Mean score and paired change against the baseline with bootstrap intervals, share leaning yes and no, reasons for and against, and results by segment.
5. **Check robustness.** Re-run the key variants with a stronger model playing the people and compare the rankings.
6. **Report.** A dashboard an executive can read: a headline card, ranked bars, the main blockers, the model check, and the method and limits.
7. **Iterate and validate.** Screen many variants on a small panel, confirm the best on the full one, then compare with 20 to 30 real interviews.

## Limits

The people are simulated. Use the panel to rank variants and find objections, not to forecast real uptake or set prices. AI panels under-react to price, differences under about 0.3 points are noise with around 40 people per audience, and persona weights are assumptions until real data replaces them.

## Install

```bash
cp -r synthetic-panel ~/.claude/skills/
```

Then ask Claude Code something like "simulate how small-business owners would react to these three pricing options".
