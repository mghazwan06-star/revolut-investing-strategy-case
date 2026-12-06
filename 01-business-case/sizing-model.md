[← Business case](README.md) · **Step 1 of 3: Sizing model** · Next: [Deck →](../02-deck/README.md) · [Overview](../README.md)

# Sizing model: what is fixing the fund-choice stall worth?

The one-page argument is in the [business case](README.md). This page explains the model behind it.

**Question:** what is it worth to Revolut to help EEA first-time investors who stall when choosing between near-identical index funds? And how many stalled users a year would make the fix pay for itself?

**File:** [revolut-sizing-model.xlsx](revolut-sizing-model.xlsx). It opens in Excel, Numbers or Google Sheets. GitHub cannot preview it, so the key results are below.

| Sheet | What it is for |
| --- | --- |
| Start here | The question, the live answer (Low / Base / High) and links to every sheet |
| How it works | The model in eight plain steps, with live numbers. Read this first if you are new to it |
| Inputs | Every number used (I1 to I15), its range, why, and a link to its source. Change the blue cells |
| Model | The calculation, line by line, with what each line means |
| Sensitivity | Net value by pool size and pass-through, and break-even by pass-through |
| Options | The five ways to close the stall, and why the comparison wins |
| Test plan | The experiment that would settle it: effect size and users needed |
| Checks | Five automatic tests that the model hangs together (all should say OK) |
| Sources | Every external figure, with link, date checked and status |

## Result in one line

In the Base case, the fix breaks even once about **36,000 stalled users a year** reach it. This is a threshold, not a forecast. For scale only, it is about 0.05% of Revolut's 68.3m retail customers worldwide; the EEA count is not published. The Low case needs about 400,000 and the High case about 3,400. The answer depends far more on how much of the test lift turns into real purchases than on any other input. That is the thing a controlled experiment has to measure.

## Key outputs (one yearly cohort, 3-year view)

| | Low | Base | High |
| --- | --- | --- | --- |
| Stalled pool (users a year, illustrative) | 50,000 | 200,000 | 500,000 |
| Extra first-order rate (test lift 20 pts × pass-through) | 2% | 5% | 10% |
| Extra first-time investors a year | 1,000 | 10,000 | 50,000 |
| Brokerage revenue per extra investor, 3 years | €4 | €18 | €75 |
| Acquisition cost avoided per extra investor | €40 | €80 | €160 |
| Total value of the cohort | €44k | €0.98m | €11.7m |
| Cost over 3 years | €350k | €175k | €80k |
| **Net value** | **(€306k)** | **€0.80m** | **€11.7m** |
| **Stalled users a year needed to break even** | **~398,000** | **~36,000** | **~3,400** |

## What I learned from building it

1. **Brokerage fees alone barely justify the fix.** Revolut's EEA brokerage earned about 0.8% of average client securities in 2025 (my calculation from its audited report). A student putting €100 a month into a free ETF plan therefore earns Revolut only a few euros a year. On fees alone, the Base case breaks even only at about 195,000 stalled users a year.
2. **The case rests on activation, not trading, and activation is valued by a proxy.** Revolut already has these first-time investors as customers. A listed European broker (XTB) pays about €160 to win each new investing client. An existing customer who starts investing is worth part of that, and that is where most of the value sits. I count only 25% to 100% of the €160, because XTB's clients trade more actively. The €160 is a proxy for an investor's worth, not cash Revolut saves. How much of it counts is the **second most important assumption** (third table on the Sensitivity sheet): break-even is about 195,000 stalled users a year at 0% (fees only), 60,000 at 25%, 36,000 at 50% (Base) and 20,000 at 100%.
3. **The biggest unknown is the pass-through.** The prototype test measured understanding and choice, not purchases. At 5% pass-through, Base needs about 180,000 stalled users a year to pay back. At 25% it pays back from about 36,000. The sensitivity sheet shows the whole grid.

## How a test would settle it

| Item | Low | Base | High |
| --- | --- | --- | --- |
| Extra first-order rate among users who would have stalled | 2 pts | 5 pts | 10 pts |
| Effect to detect across everyone who opens a fund page (× 80% who would stall) | 1.6 pts | 4 pts | 8 pts |
| Users needed per group (baseline 20%, 5% significance, 80% power) | 10,098 | 1,680 | 444 |

- **Primary metric:** first order within 7 days of opening a broad index fund page.
- **Guardrails:** trades per month, the share of first buys in single stocks, leveraged products or CFDs, advice-reading complaints, and support contacts. None of these may rise.
- **Stop rule:** stop or redesign if the primary metric does not move at the Low effect size, or if any guardrail gets worse.

## Inputs and sources

| Type | What | Source |
| --- | --- | --- |
| Sourced | EEA brokerage income €93.0m (2025); client securities €9.10bn → €13.60bn | Revolut Securities Europe UAB audited annual reports 2024 and 2025 |
| Sourced | 68.3m retail customers (end 2025) | Revolut 2025 results |
| Sourced | €160 average cost to acquire a new client | XTB preliminary 2025 results |
| Primary | Test lift: 40% to 60% chose a fund and could explain why | [Prototype test](../03-test-results/README.md), 30 first-time investors |
| Primary | €100/month default plan amount shown in the app | [Teardown log](../appendix/a2-app-review/teardown-log.md), screen S44 |
| Assumption | Stalled pool, pass-through, contribution, passive yield, persistence, share of acquisition cost counted, build cost | Ranges, labelled on the Inputs sheet |

## Limits, stated plainly

- I have no Revolut internal data. The stalled pool is an illustrative range, not a measured figure.
- The lift comes from a 30-person test of understanding, not a test of real purchases. The 20-point lift is applied to users who stalled. In the test, the view moved 20 of the 60 people who could not choose (a third), so 20 points is the cautious reading.
- "Acquisition cost avoided" is a benchmark value, not cash Revolut saves.
- Retention and extra deposits are left out of the totals on purpose, so the case does not lean on unmeasured upside.
- Balances assume steady contributions and no market return. The build cost is my assumption, not a quote.
