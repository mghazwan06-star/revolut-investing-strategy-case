[← Deck](README.md) · **Step 2 of 3: Deck storyline** · Next: [Test results →](../03-test-results/README.md) · [Overview](../README.md)

# Deck storyline

Before designing any slide I agreed the storyline as a ghost deck: the argument as a chain of action titles, using consulting storyline methods (SCQA opening, Pyramid Principle, action titles). Every number traces to the [synthesis](../appendix/a3-user-research/synthesis.md), the [PRD](../appendix/a5-prd/prd.md) or the [teardown log](../appendix/a2-app-review/teardown-log.md).

**Update, December 2026 (second pass):** I reframed the deck as a fintech strategy case. It is now 10 slides plus an 8-slide appendix. The main slides make a decision case: context, the leak, five options, the test, the value, the risks and the recommendation. The user-research detail (journey, search screen, interviews) is compressed into one evidence slide, with the full versions in appendix A2 to A4. Nothing was cut.

## Current title chain (December 2026)

| # | Action title | Exhibit |
| --- | --- | --- |
| 1 | Revolut loses first-time investors at fund choice, not at fees. Fixing it breaks even at about 36,000 stalled users a year. | Executive summary: question, answer, test results, value |
| 2 | Revolut is pushing passive investing: its EEA brokerage nearly doubled fee income in 2025. | Fee income and client securities, 2023 to 2025 (audited reports) |
| 3 | First-time investors stall at fund choice, the point of highest intent. | Confidence curve, the search screen, interview counts |
| 4 | Five ways to close the leak: only a neutral comparison wins on value, risk and evidence. | Options matrix: value, regulatory risk, cost, evidence |
| 5 | In a 30-person test, the new view lifted confident choices from 40% to 60% and doubled risk understanding. | One square per tester |
| 6 | Fees alone barely pay for the fix. The value is turning existing customers into investors. | Low / Base / High value table; break-even by share of the €160 counted (second key assumption) |
| 7 | The biggest unknown is pass-through: how much of the test gain becomes real first orders. | Sensitivity heatmap; break-even by pass-through |
| 8 | The main risk is regulatory, not technical: the view must inform, never advise. | Regulatory, conduct, operational and strategic risks; cost to Revolut |
| 9 | Run a controlled experiment before a full build: more first orders, without more trading. | Metric, guardrails, sample sizes, steps |
| 10 | My first guess was wrong. Writing the rule down first is what caught it. | Lessons and limits |

Read as a paragraph: Revolut is investing in this exact area (2), and it loses first-time investors at one decision (3). Of five ways to fix that, one wins (4); it works in a test (5) and is worth it mainly as activation (6). Pass-through is the biggest unknown and the share of the €160 counted the second (6, 7), and the main risk is regulatory (8). So run an experiment that measures both before building (9).

**Earlier update, November 2026:** after the prototype test the deck grew to 12 slides, results first. That version is kept in `visuals-src/deck-v2/` (not in this repository). The chain below is the original 8-slide plan from October.

## SCQA

- **Situation:** Revolut puts investing inside the bank app, and cheap index funds are available to EEA customers (Secondary, 2025 annual results).
- **Complication:** students who decide to invest long-term search "S&P 500", see three near-identical funds, cannot tell them apart, and leave.
- **Question:** how can Revolut help a first-time student choose a fund with confidence, without giving advice?
- **Answer:** show the facts the app already holds side by side, in plain words, with no ranking, and a two-line risk summary before the first order.

## Title chain (original 8 slides)

| # | Action title | Exhibit | Confidence |
| --- | --- | --- | --- |
| 1 | Students stall at choosing a fund, not at fees. A neutral side-by-side view could fix it. | Executive summary: SCQA plus three reasons and next step | Solid |
| 2 | I tested four guesses with an app walkthrough and six student interviews, using a rule set in advance. | Process row plus sample by segment | Solid |
| 3 | Students lose the most confidence at one step: choosing between near-identical funds. | Journey map | Solid, n = 6 |
| 4 | Five of six students struggled to pick between similar funds. None were surprised by fees. | Evidence grid | Solid, n = 6 |
| 5 | Search "S&P 500" and three funds appear, with nothing that says how they differ. | Annotated screenshot | Solid |
| 6 | Only one of my starting guesses held up, and in a narrower form than I wrote it. | Hypothesis scorecard | Solid |
| 7 | The fix uses facts the app already has: side by side, in plain words, with no ranking. | Four design principles plus flow | Proposal |
| 8 | Success means more confident first purchases without more trading, tested first with a prototype. | Metric, guardrails, rollout, limits | Proposal; baselines to be measured |

Read as a paragraph, the titles argue: the stall is at fund choice (1), here is how I know (2 to 5), my own guesses were mostly wrong (6), so the fix targets choice with existing data (7), and here is how I would know it worked (8).

---

[← Deck](README.md) · [Overview](../README.md)
