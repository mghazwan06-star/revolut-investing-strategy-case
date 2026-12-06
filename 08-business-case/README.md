[← Prototype test](../07-prototype-test/README.md) · **Step 8 of 8: Business case** · [Sizing model →](sizing-model.md) · [Overview](../README.md)

# Business case: winning back first-time investors who stall at fund choice

**One page, for a strategy or finance reader.** Every figure names its source. **Sourced** means public filings or results. **Primary** means my own walkthrough, interviews and test. **Assumption** means a stated range, not a fact. The model behind the numbers: [revolut-sizing-model.xlsx](revolut-sizing-model.xlsx) ([summary](sizing-model.md)).

## The case in four lines

- **Situation.** Investing is one of Revolut's growth lines. Its EEA brokerage nearly doubled fee income in 2025, to €81.1m, and since December 2024 it has offered free ETF investment plans to every customer. *Sourced.*
- **Complication.** Students who decide to invest for the long term find index funds easily. They then stall when several near-identical funds appear with nothing explaining the difference. 5 of 6 students I interviewed struggled at that screen, and both who had never invested left the app there. *Primary.*
- **Resolution.** A neutral side-by-side view of funds that track the same index, plus a plain-words risk summary. In a 30-person test, confident choices rose from 40% to 60% and risk understanding from 30% to 60%. *Primary.*
- **What it is worth.** In the Base case, the model estimates the fix pays back once about **36,000 stalled users a year** reach it. That is about 0.05% of Revolut's 68.3m retail customers worldwide. Across cautious to optimistic cases, the break-even ranges from about 398,000 to about 3,400. *Model, with assumptions labelled.*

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

## 3. What it is worth

From one yearly cohort, over 3 years. The full model, sensitivity grid and sources are in [the sizing model](sizing-model.md).

| | Low | Base | High |
| --- | --- | --- | --- |
| Extra first-time investors a year | 1,000 | 10,000 | 50,000 |
| Value per extra investor (fees + acquisition cost avoided) | €44 | €98 | €235 |
| Net value after cost | (€306k) | €0.80m | €11.7m |
| Stalled users a year needed to break even | ~398,000 | ~36,000 | ~3,400 |

Three things drive the answer:

1. **Fees alone are small.** The EEA brokerage earns about 0.8% of average client securities a year (my calculation from its 2025 report). A student putting €100 a month into a free plan earns Revolut only a few euros a year.
2. **The value is activation.** These students are already Revolut customers. Turning one into an investor is worth part of the roughly €160 a peer pays to win a new investing client. I count 25% to 100% of it.
3. **The swing factor is pass-through,** meaning how much of the test gain becomes real first orders. At 25% the Base case pays back from about 36,000 stalled users a year. At 5% it needs about 180,000.

## 4. Recommendation

**Run a controlled experiment before a full build.** Show the new view to half of new EEA users who open a broad index fund page, and measure:

| KPI | Role | Target |
| --- | --- | --- |
| First order within 7 days of opening a broad index fund page | Primary | Up; baseline to be measured |
| Share of first orders set up as a recurring ETF plan; still investing after 90 days | Secondary | Up; baseline to be measured |
| Trades per month; share of first buys in single stocks, leveraged products or CFDs | Guardrail | Must not rise |
| Complaints that the screen reads as advice; support contacts per new investor | Guardrail | Must not rise |

The test randomises everyone who opens a fund page, and only those who would have stalled can be won back, so the effect is smaller across the whole group: 4 points in the Base case (5 points × the 80% who would stall, on a 20% baseline). Detecting it needs about 1,700 users per group; the cautious effect (1.6 points) needs about 10,100. **Stop or redesign** if the primary metric does not move at the cautious effect size, or if any guardrail gets worse.

## 5. Risks

- **Information versus advice.** Under MiFID II, a personal recommendation counts as advice. The view must show neutral facts only, with no ranking, "best" or badges. In the test, 10% still read it as advice, so compliance review comes before launch. *Secondary; legal texts not read by me.*
- **Over-trading.** More confidence could mean more risk-taking. The guardrails above watch for it.
- **Cost of being wrong.** A wrong figure in a comparison view is worse than none. Values must come from the same source as the fund page.
- **Root cause.** Some students had no investing goal at all. The view helps people choose, but it cannot give them a reason to invest.

## 6. What this case does not claim

I have no Revolut internal data. The size of the stalled pool is an illustrative range. The lift comes from a 30-person test of understanding and choice, not of real purchases, and everyone saw both versions. "Acquisition cost avoided" is a benchmark value, not cash saved. Retention and extra deposits are left out of the totals, as upside to be measured.
