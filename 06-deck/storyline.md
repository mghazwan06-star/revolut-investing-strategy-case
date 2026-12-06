[← Deck](README.md) · **Step 6 of 8: Deck** · Next: [Prototype test →](../07-prototype-test/README.md) · [Overview](../README.md)

# Deck storyline

Before designing any slide I agreed the storyline as a ghost deck: the argument as a chain of action titles, using consulting storyline methods (SCQA opening, Pyramid Principle, action titles). Every number traces to the [synthesis](../03-research/synthesis.md), the [PRD](../05-prd/prd.md) or the [teardown log](../02-teardown/teardown-log.md).

**Update, December 2026:** I reframed the deck as a fintech strategy case, with the business case added. It is now 10 slides plus a 5-slide appendix. The main slides answer "what is it worth to Revolut?". The method, my guesses, the proposal and the test detail moved to the appendix (A1 to A5). Nothing was cut.

## Current title chain (December 2026)

| # | Action title | Exhibit |
| --- | --- | --- |
| 1 | Revolut loses first-time investors at fund choice, not at fees. Fixing it could pay back at about 36,000 stalled users a year. | Executive summary: question, answer, test results, value |
| 2 | Revolut is pushing passive investing: its EEA brokerage nearly doubled fee income in 2025. | Fee income and client securities, 2023 to 2025 (audited reports) |
| 3 | Students lose the most confidence at one step: choosing between near-identical funds. | Journey map |
| 4 | Search "S&P 500" and three funds appear, with nothing that says how they differ. | Annotated screenshot |
| 5 | Five of six students struggled to pick between similar funds. None were surprised by fees. | Evidence grid |
| 6 | In a 30-person test, the new view lifted confident choices from 40% to 60% and doubled risk understanding. | One square per tester |
| 7 | Fees alone barely pay for the fix. The value is turning existing customers into investors. | Low / Base / High value table; value per investor split |
| 8 | The case turns on one number: how much of the test gain becomes real first orders. | Sensitivity heatmap; break-even by pass-through |
| 9 | Run a controlled experiment before a full build: more first orders, without more trading. | Metric, guardrails, sample sizes, steps |
| 10 | My first guess was wrong. Writing the rule down first is what caught it. | Lessons and limits |

Read as a paragraph: there is a leak worth fixing (1), Revolut is investing in this exact area (2), here is where and why it leaks (3 to 5), the fix works in a test (6), it is worth it mainly as activation (7), one unknown decides it (8), so run an experiment that measures it (9).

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
