[← Overview](../README.md) · **Step 1 of 3: Business case** · Next: [Sizing model →](sizing-model.md)

# Business case: winning back first-time investors who stall at fund choice

**One page, for a strategy or finance reader.** Every figure names its source. **Sourced** means public filings or results. **Primary** means my own walkthrough, interviews and test. **Assumption** means a stated range, not a fact. The model behind the numbers: [revolut-sizing-model.xlsx](revolut-sizing-model.xlsx) ([summary](sizing-model.md)).

## The case in four lines

- **Situation.** Investing is one of Revolut's growth lines. Its EEA brokerage nearly doubled fee income in 2025, to €81.1m, and since December 2024 it has offered free ETF investment plans to every customer. *Sourced.*
- **Complication.** First-time investors who decide to invest for the long term find index funds easily. They then stall when several near-identical funds appear with nothing explaining the difference: the point of highest intent. 5 of 6 interviewees struggled at that screen, and both who had never invested left the app there. *Primary; all interviewees and testers were university students.*
- **Resolution.** Of five options, a neutral same-index comparison is the only one that closes the stall, stays on the information side of the advice line, and has test evidence. In a 30-person test, the share who could choose a fund and explain why rose from 40% to 60%, and risk understanding from 30% to 60%. *Primary.*
- **What it is worth.** In the Base case, the fix breaks even once about **36,000 stalled users a year** reach it. This is a threshold, not a forecast. For scale only, it is about 0.05% of Revolut's 68.3m retail customers worldwide; the EEA count is not published. Across cautious to optimistic cases, the break-even ranges from about 398,000 to about 3,400. *Model, with assumptions labelled.*

## 1. Why this matters to Revolut now

| Signal | Figure | Type |
| --- | --- | --- |
| Group Wealth revenue (crypto, commodities, trading, savings) | $876m in 2025, up 31% | Sourced: Revolut 2025 results |
| EEA brokerage fee and commission income | €41.8m (2024) → €81.1m (2025) | Sourced: Revolut Securities Europe UAB annual reports |
| Client securities held by the EEA brokerage | €9.10bn → €13.60bn, up 49% | Sourced: same reports |
| Free recurring ETF plans | Launched Dec 2024, on every plan | Sourced: same reports |
| Cost for a European broker to win one new client | about €160 (XTB, 2025) | Sourced: XTB results |

Revolut is clearly pushing passive investing to its existing customers. The bottleneck is not getting people to the Invest tab. It is the moment a first-timer has to pick one fund out of several that look the same.

## 2. Where the funnel leaks

Searching "S&P 500" shows three funds that track the same index. They differ only in name, unit price and the words "Dist" or "Acc". Cost, size and risk exist on each fund's own page but are never shown side by side (screens S40 to S44, *Primary*).

- In interviews, fund choice was the only issue that passed a rule I wrote before the first interview: raised by at least 3 of 6, or a reason 2 stopped. *Primary.*
- My own first guess, that fees put people off, did not hold: 0 of 6 were surprised by fees.

## 3. Options considered

| Option | Value to Revolut | Regulatory and conduct risk | Cost and speed | Evidence |
| --- | --- | --- | --- | --- |
| Do nothing | None: the leak stays | Low | Zero | Both never-invested interviewees left at this screen |
| Education content ("Get started with ETFs" higher) | Low: explains ETFs, not which of three funds | Low | Low, fast | Already in the app (S41); interviewees still stalled |
| Recommend a default fund | Possibly high | **High:** likely a personal recommendation under MiFID II | Medium: needs a suitability process | Not wanted: "I don't think I need someone to tell me what to buy" (P6) |
| Steer to the Robo-Advisor | Higher per € (0.75% a year, VAT included) | Medium: pushes a costlier product at the moment of choice | Low: product exists | Does not serve someone who already chose an index fund |
| **Neutral same-index comparison** | **Modelled below** | Medium, managed: information, not advice | Low to medium: data already on each fund page | **Tested:** 40% → 60% could choose and explain (n = 30) |

Scores are qualitative judgements from the evidence in each row; only the chosen option is sized. The Robo-Advisor fee is from Revolut's help centre (Secondary, checked Oct 2026).

## 4. What it is worth

From one yearly cohort, over 3 years. The full model, sensitivity grid and sources are in [the sizing model](sizing-model.md).

| | Low | Base | High |
| --- | --- | --- | --- |
| Extra first-time investors a year | 1,000 | 10,000 | 50,000 |
| Value per extra investor (fees + acquisition cost avoided) | €44 | €98 | €235 |
| Net value after cost | (€306k) | €0.80m | €11.7m |
| Stalled users a year needed to break even | ~398,000 | ~36,000 | ~3,400 |

Three things drive the answer:

1. **Fees alone are small.** The EEA brokerage earns about 0.8% of average client securities a year (my calculation from its 2025 report). A first-time investor putting €100 a month into a free plan earns Revolut only a few euros a year.
2. **The value is activation.** These first-time investors are already Revolut customers. Turning one into an investor is worth part of the roughly €160 a peer pays to win a new investing client. That is a proxy for what an investor is worth, not cash saved: Revolut does not pay it for customers it already has. I count 25% to 100% of it, and it is the **second most important assumption**: break-even is about 195,000 stalled users a year at 0% (fees only), 60,000 at 25%, 36,000 at 50% (Base) and 20,000 at 100%.
3. **The swing factor is pass-through,** meaning how much of the test gain becomes real first orders. At 25% the Base case pays back from about 36,000 stalled users a year. At 5% it needs about 180,000.

## 5. How an investor would read this

**The question an equity analyst would ask:** do free ETF plans water down what Revolut earns per euro invested, or does turning more customers into investors pay for it? Revolut is not listed, so this is how a public-markets reader would frame the case, not a view on its valuation. *Sourced figures; ratios are my calculations.*

| EEA brokerage (Revolut Securities Europe UAB) | 2024 | 2025 |
| --- | --- | --- |
| Average client securities (mean of start and end of year) | €6.03bn | €11.35bn |
| Fee and commission income ÷ average client securities | 0.69% | 0.71% |
| Net operating income ÷ average client securities | 0.82% | 0.82% |

The average of two year-end balances is a rough measure: balances grew fast within each year, partly from market moves.

1. **No visible dilution yet.** 2025 was the first full year of free ETF plans, and income per euro of client securities held steady. Fee income grew 1.94x while average client securities grew 1.88x, so the two moved almost together. (Comparing fee growth with year-end balances, +94% against +49%, makes the gap look bigger than it is.) **Caveat:** CFDs also launched across most of the EEA in 2025, and the reports do not split income by product, so higher-margin trading could be masking lower ETF yields. One year is not a trend. **What to watch in the 2026 report:** whether fee income per euro falls as ETF plans grow, and whether portfolio management income (Robo-Advisor: €0.5m in 2024, €2.2m in 2025) keeps rising.
2. **A new passive investor is worth activation, not commissions.** At about 0.8% a year, a first-time investor with a small balance earns Revolut a few euros a year: about €18 of the €98 Base value per extra investor over three years. The rest is a share of the ~€160 a listed peer (XTB) pays to win a client, a proxy for an investor's worth, not cash saved. So the fix should be judged on activation and retention, which only Revolut's own data can measure, not on brokerage revenue.
3. **The highest-revenue routes carry the most conduct risk.** A default fund or a steer to the Robo-Advisor (0.75% a year) would earn more per euro, but the first is likely a personal recommendation under MiFID II and the second pushes a costlier product at the moment of choice (sections 3 and 7). The neutral comparison gives up that upside for a route compliance can sign off. Read it as capped upside with lower regulatory risk, not as the revenue-maximising option.

**What would change this view:** a fall in fee income per euro in the 2026 report while ETF plans keep growing would mean dilution is real, and activation would have to carry more of the case. A split of income by product in future reports would let the CFD caveat be tested directly.

## 6. Recommendation

**Run a controlled experiment before a full build.** Show the new view to half of new EEA users who open a broad index fund page, and measure:

| KPI | Role | Target |
| --- | --- | --- |
| First order within 7 days of opening a broad index fund page | Primary | Up; baseline to be measured |
| Share of first orders set up as a recurring ETF plan; still investing after 90 days | Secondary | Up; baseline to be measured |
| Trades per month; share of first buys in single stocks, leveraged products or CFDs | Guardrail | Must not rise |
| Complaints that the screen reads as advice; support contacts per new investor | Guardrail | Must not rise |

The test randomises everyone who opens a fund page, and only those who would have stalled can be won back, so the effect is smaller across the whole group: 4 points in the Base case (5 points × the 80% who would stall, on a 20% baseline). Detecting it needs about 1,700 users per group; the cautious effect (1.6 points) needs about 10,100. **Stop or redesign** if the primary metric does not move at the cautious effect size, or if any guardrail gets worse.

## 7. Risk and regulation

- **Information versus advice.** Under MiFID II, a personal recommendation counts as advice. The view must show neutral facts only, with no ranking, "best" or badges. In the test, 10% still read it as advice, so compliance review comes before launch. *Secondary; legal texts not read by me.*
- **Over-trading.** More confidence could mean more risk-taking. The guardrails above watch for it.
- **Data accuracy.** A wrong figure in a comparison view is worse than none. Values must come from the same source as the fund page.
- **Cost to Revolut.** €50k to €200k one-off for build and compliance review, plus €10k to €50k a year to run (assumptions, not quotes). Both are included in the break-even.
- **Root cause.** Some interviewees had no investing goal at all. The view helps people choose, but it cannot give them a reason to invest.

## 8. What this case does not claim

I have no Revolut internal data. The size of the stalled pool is an illustrative range. The lift comes from a 30-person test of understanding and choice, not of real purchases, and everyone saw both versions. "Acquisition cost avoided" is a benchmark value, not cash saved. Retention and extra deposits are left out of the totals, as upside to be measured.
