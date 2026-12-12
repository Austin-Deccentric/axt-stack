---
name: synthetic-panel
description: Test offers, prices, policies, features or messages on an AI-simulated panel of a target audience, rank the variants and surface objections. Use when asked to simulate how a group of people would react before talking to real ones.
---

# Synthetic panel: test variants on simulated people

An AI plays each member of a panel, reads each variant, and answers in its own words how likely it is to take it up. A second AI call turns each answer into a score from 1 to 5. The method follows Semantic Similarity Rating (SSR) from Maier et al. 2025, "LLMs Reproduce Human Purchase Intent via Semantic Similarity Elicitation of Likert Ratings" (arXiv 2510.08338).

Good for: ranking variants against each other, and finding the objections to probe in real interviews. Not good for: forecasting real uptake or setting prices. State this limit to the person and on every output.

Starter files are in `templates/`: `personas.example.yaml` (setting, a sentence template and weighted traits per audience), `variants.example.yaml` (the question, the baseline and the variants per audience) and `anchors.yaml`. Copy and edit them for each new test.

## 1. Frame the test

Agree these with the person before running anything. Ask only for what you cannot infer.
- **Audiences.** Who decides, and their setting (country, city, situation). Use a separate panel for each side of a market (for example buyers and sellers).
- **Question.** For example: "How likely are you to sign up / buy / support this? Answer honestly in your own words." Match the verb to the decision.
- **Baseline.** Today's offer or the status quo. Every variant is compared with it.
- **Variants.** In round 1, change one lever at a time. Combine the levers that worked only in a later round.
- **Exclusions.** Record anything the person says is not feasible, and never test it.
- **Placeholders.** Label any number that is not decided as a placeholder, everywhere it appears.

## 2. Build the pieces

If the project already has an implementation, reuse it and make any audience-specific wording come from data files, not code. Otherwise build a small Python package with these files (see `templates/`).

- `personas.yaml`: weighted traits for each audience. Choose traits that drive the decision: income (and how the person thinks about it), savings, current arrangement, past bad experiences, trust in formal companies, tech or banking access, dependants or obligations. Sample with a fixed seed so the same people answer every variant. Render each persona as one plain sentence.
  - Describe money the way the person thinks about it. For example, give gross income plus what they already pay out today, rather than a net figure that can make a fair offer look unfair.
  - The weights are assumptions. Say so, and replace them with interview data when it exists.
- `variants.yaml`: one entry per variant, with `id`, `audience`, `title`, `name` (a plain-English label), `terms` (a one-line summary of the key numbers) and `text` (the full offer as the respondent reads it). Keep all shared wording identical across variants so that only the lever changes. Executives must be able to read `name` and `terms` without knowing any ids.
- `anchors.yaml` (only for SSR): about six sets of five reference statements, ordered from "definitely not" to "definitely yes", using the same verb as the question.

## 3. Run the panel

For every pair of persona and variant:
1. **Answer.** System prompt: "You are taking part in a product research survey in <setting>. Impersonate the person described below and answer as they would, from their situation, worries and money. Reply in one to three sentences." Then the persona. The user message is the variant text followed by the question. Do not tell the persona to be sceptical; it biases the results.
2. **Score (the headline number).** In a separate call, a "Likert rating expert" maps the answer to one digit from 1 to 5. Define 1 as a clear refusal, 3 as undecided, and 5 as an enthusiastic yes.
   - Accept only a bare 1 to 5. Respondents often say "7 out of 10", and the scorer copies it. If the reply is not a single digit from 1 to 5, retry once with this added: "Ignore any '<n> out of 10' the respondent gives; map their overall leaning onto 1-5."
   - After the run, check that almost no answers are left unscored.
3. **Optional: the paper's own scores.**
   - SSR: embed the answer and every anchor. For each anchor set, take the cosine similarities to its five anchors, subtract the smallest, and normalise them to sum to 1. Average over the sets to get p(r). The score is the sum of r × p(r).
   - DLR: ask the persona for a single digit.
   - Small local embedders separate answers poorly. Before trusting SSR, score a handful of hand-labelled answers and check that the correlation is at least 0.6. If it is lower, keep SSR in the data only.
4. **Cache every call** on disk, keyed by model, temperature, prompts and sample number. Re-runs are then free and identical, and unchanged variants cost nothing in later rounds.

Models and cost:
- Use a small, cheap model (for example Haiku) for the role-play and the scoring. Calling the API directly is the cheapest route.
- If you call through the Claude Code command line (`claude -p`):
  - Run it from an empty temporary folder.
  - Pass `--tools "" --strict-mcp-config --disable-slash-commands --setting-sources project --no-session-persistence`.
  - Put the prompt before `--tools` or after `--`, so it is not read as the tools value.
  - This removes tools, MCP servers, skills and user settings from every call. The command line still adds its own built-in context, so input tokens stay well above the size of the prompt.
- Skip DLR unless you need to compare with the paper. It is a third of all calls.
- Score one answer per call. Batched scoring gave noticeably different scores in a past run, enough to change the ranking.

## 4. Analyse

- **Per variant:** the mean score with a 90% bootstrap interval; the change against the baseline, paired within the same people, with its interval; the share leaning yes (4 or 5) and leaning no (1 or 2).
- **Reasons:** tag each answer against a fixed list of reasons for and against, one list per audience. Tagging about 20 answers per call matched one-at-a-time tagging closely. Report the share of answers that raise each reason, for each variant.
- **Segments:** the mean score by key trait group.
- **Noise:** with about 40 people per audience, treat differences under about 0.3 points as too close to call.
- **Sanity flags:**
  - If results run against basic economics (for example, a higher price or fee scores better than a lower one), mark that lever unreliable. AI panels under-react to price.
  - Check whether combined variants beat their parts. They often do not.

## 5. Check robustness before trusting a ranking

- Re-run the key variants with a stronger model playing the people (for example Sonnet). Keep the same scorer, so only the role-play changes.
- Compare the ranks for each audience:
  - If the rank correlation is high (about 0.8 or more), the ranking is robust.
  - If it is low, tell the person that audience's results are unreliable.
- Consider the largest model only for a small sample, and only if the first two disagree.

## 6. Report

Publish a dashboard (use a dashboard artifact type if one is available) with:
1. **Headline:** one line per audience, and a card for the "variant to test first" with its plain terms, score and share leaning yes, next to the baseline.
2. **Ranking:** one ranked bar chart per audience covering every variant, each labelled with its plain name and terms. Colour bars as best or within 0.3 of the best, clearly lower, or baseline. Stripe the unreliable ones.
3. **Blockers:** a "what still holds them back" comparison of the top objections, baseline against the best variant.
4. **Model check:** a slope chart from each variant's rank with model A (left) to its rank with model B (right).
5. **Detail:** a folded section with the full reason tables and every answer, with a variant picker.
6. **Method and limits:** say the people are simulated, list the placeholder numbers, give the noise threshold, and say which model played which role.

In chat, lead with the winning terms in plain words, the score against the baseline, and the main blocker. Then give the caveat and the next test. Keep it short and free of jargon.

## 7. Iterate cheaply

- **Screen, then confirm:** try many new variants on about 15 people per audience, then run only the top 3 or 4, plus the baseline, on the full panel.
- Keep a results folder per round and a combined table across rounds.
- Save the winners, exclusions and reliability notes to project memory.

## 8. Validate with real people

Run 20 to 30 real interviews on the same variants. Compare them with the panel using the paper's measures:
- KS similarity of the answer distributions.
- Correlation attainment: how well the panel's variant means correlate with the real ones, compared with real people's own split-half agreement.

Rely more on the panel only if it tracks the real answers.
