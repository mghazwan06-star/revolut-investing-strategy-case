# Revolut investing: the activation gap at fund choice

**A fintech strategy case on Revolut's EEA investing business** · Muhammad Ghazwan, BSc Economics and Business Economics (Finance), University of Amsterdam · Oct to Dec 2026 · *Independent student project, not affiliated with Revolut.*

**Revolut gets first-time investors as far as the fund list, then loses them at the choice. I found where the funnel leaks, compared five ways to close it, tested the best one with 30 people, and sized what it is worth from audited filings.**

![Overview. Revolut loses first-time investors at fund choice, not at fees. Fixing it breaks even at about 36,000 stalled users a year. The question: what is it worth to Revolut to help a first-time investor choose with confidence, without giving advice? My answer in three parts: close the leak with a neutral same-index comparison, chosen over four alternatives; value it as activation, not fees; prove it with a controlled experiment before a full build. Test results, today versus new view: chose a fund and could say why 40% to 60%; understood the risk 30% to 60%; read the screen as advice 30% to 10%. What it is worth: Base-case break-even at about 36,000 stalled users a year; a threshold, not a forecast; for scale only, 0.05% of Revolut's 68.3m customers worldwide, EEA count not published.](02-deck/slides/slide-01-overview.png)

## Results at a glance

| | Result | Source |
| --- | --- | --- |
| **Where investors drop out** | At fund choice, not at fees: 5 of 6 interviewees struggled there, 0 of 6 were surprised by fees | [6 interviews](appendix/a3-user-research/synthesis.md) |
| **Best of five options** | A neutral same-index comparison: closes the stall, stays information rather than advice, testable | [Options](01-business-case/README.md#3-options-considered) |
| **Could pick a fund and explain why** | 40% → **60%** | [30-person test](03-test-results/README.md) |
| **Understood the risk** | 30% → **60%** | [30-person test](03-test-results/README.md) |
| **Read the screen as advice** (lower is better) | 30% → **10%** | [30-person test](03-test-results/README.md) |
| **Break-even, Base case** | ~**36,000** stalled users a year: a threshold, not a forecast (range ~3,400 to ~398,000) | [Sizing model](01-business-case/sizing-model.md) |
| **Recommendation** | A controlled experiment before a full build, with guardrails against over-trading | [Business case](01-business-case/README.md#6-recommendation) |

**The story in four lines**
- **The business:** Revolut's EEA brokerage nearly doubled fee income in 2025, to €81.1m, and has offered free ETF plans to every customer since December 2024. Passive investing is a growth line.
- **The leak:** first-time investors who decide to invest find index funds easily, then stall when three near-identical funds appear with nothing explaining the difference. That is the point of highest intent, and both never-invested interviewees left there.
- **What it is worth:** a passive investor earns Revolut only a few euros a year in fees, so fees alone barely justify a fix. The value is activation: turning customers Revolut already has into investors, worth part of the ~€160 a peer broker pays to win one.
- **What decides it:** first, how much of the test gain turns into real first orders, which only a live experiment can measure; second, how much of the €160 benchmark counts as value. Both are shown as ranges.

**Read by role**

| You are | Read | Time |
| --- | --- | --- |
| Banking, fintech or finance | [Business case](01-business-case/README.md) → [sizing model](01-business-case/sizing-model.md) → [test results](03-test-results/README.md) | 10 min |
| Equity research or investing | [Business case](01-business-case/README.md) → [how an investor would read it](01-business-case/README.md#5-how-an-investor-would-read-this) → [sizing model](01-business-case/sizing-model.md) | 10 min |
| Strategy or consulting | [Business case](01-business-case/README.md) → [the 10-slide deck](02-deck/) → [synthesis](appendix/a3-user-research/synthesis.md) | 15 min |
| Product | [Synthesis](appendix/a3-user-research/synthesis.md) → [PR/FAQ](appendix/a4-prfaq/prfaq.md) → [PRD](appendix/a5-prd/prd.md) → [test results](03-test-results/README.md) | 20 min |

**Jump to:** [Context](#why-it-matters-to-revolut) · [The leak](#where-the-funnel-leaks) · [Options](#options-considered) · [Test](#the-test) · [Value](#what-it-is-worth) · [Risk](#risk-and-regulation) · [Recommendation](#recommendation) · [Appendix](#appendix-the-full-evidence-trail)

---

## Why it matters to Revolut

![Revolut is pushing passive investing: its EEA brokerage nearly doubled fee income in 2025. Fee and commission income of Revolut Securities Europe UAB: €6.0m in 2023, €41.8m in 2024, €81.1m in 2025, 1.9 times in 2025. Client securities held: €2.96bn, €9.10bn, €13.60bn, up 49% in 2025. Other signals: free ETF investment plans on every plan since December 2024; group Wealth revenue $876m, up 31%; 68.3m retail customers, up 30%, over 63% of new customers through word of mouth or referral. The traffic is there; the bottleneck is the moment a first-timer has to pick one fund.](02-deck/slides/slide-02-why-now.png)

## Where the funnel leaks

![First-time investors stall at fund choice, the point of highest intent. Confidence at each step of a first purchase, 1 to 5: arrive 4, sign up 3, choose a fund 1.5 to 2, order 4, after 3. The search screen for S&P 500 shows three funds on one index, differing only by name, unit price and Dist or Acc. Interviews: 5 of 6 struggled to choose between near-identical funds; 2 of 2 never-invested interviewees left at this screen; 0 of 6 were surprised by fees. The traffic and intent are there; the conversion is lost at one decision.](02-deck/slides/slide-03-evidence.png)

> "The problem wasn't finding products. It was knowing how to choose between them." (an interviewee who had never invested)

Only fund choice passed a decision rule I set before the first interview. Fees, my own first guess, did not. Every count is in the [synthesis](appendix/a3-user-research/synthesis.md).

## Options considered

![Five ways to close the leak: only a neutral comparison wins on value, risk and evidence. Do nothing: no value, the leak stays. Education content: low value, explains ETFs but not which of three funds; already in the app and interviewees still stalled. Recommend a default fund: possibly high value but high regulatory risk, likely a personal recommendation under MiFID II, and not wanted by interviewees. Steer to the Robo-Advisor: higher fee per euro (0.75% a year) but not what they searched for, and it pushes a costlier product at the moment of choice. Neutral same-index comparison: modelled value, Base break-even about 36,000 stalled users a year (estimate); medium, managed risk; low to medium cost because the data is already on each fund page; tested, could choose and explain 40% to 60% (n = 30).](02-deck/slides/slide-04-options.png)

## The test

I tested the comparison with 30 first-time investors who had never invested online or used Revolut, none of them from the interviews (all university students). Each did the same task on today's screens and on the new view.

![In a 30-person test, the new view lifted confident choices from 40% to 60% and doubled risk understanding. One square per tester, today and new: chose a long-term fund and could explain why 40% to 60%, plus 20 points; saw the risk and could explain it 30% to 60%, twice as many; read the screen as advice 30% to 10%, minus 20 points. Still open: 40% still could not choose and explain; 1 in 10 still read it as advice; everyone saw both versions, so some gain may be practice.](02-deck/slides/slide-05-results.png)

**Still open:** 40% still could not choose and explain, and 10% still read the view as advice. Setup and limits: [test results](03-test-results/README.md).

## What it is worth

![Fees alone barely pay for the fix. The value is turning existing customers into investors. One yearly cohort over 3 years, Low, Base, High: stalled users a year 50,000, 200,000, 500,000; extra first-order rate 2%, 5%, 10%; extra first-time investors 1,000, 10,000, 50,000; value per extra investor €44, €98, €235; cost €350k, €175k, €80k; net value minus €306k, €0.80m, €11.7m; stalled users a year to break even about 398,000, 36,000, 3,400. Most of the value per investor is acquisition cost avoided, a share of the €160 a peer broker pays; brokerage fees are a small part. The €160 is a proxy for an investor's worth, not cash saved, and the share counted is the second most important assumption: break-even about 195,000 stalled users a year at 0% (fees only), 60,000 at 25%, 36,000 at 50% (Base) and 20,000 at 100%.](02-deck/slides/slide-06-value.png)

What drives it:
1. **Fees are small.** The EEA brokerage earns about 0.8% of average client securities a year (my calculation from its audited 2025 report). On fees alone, the Base case needs about 195,000 stalled users a year.
2. **Activation is the value, valued by a proxy.** An existing customer who starts investing is worth part of the roughly €160 a peer broker (XTB) pays to win a new investing client. Revolut does not pay that for customers it already has, so it is a stand-in for an investor's worth, not cash saved. How much of it counts is the **second most important assumption**: break-even is about 195,000 stalled users a year at 0% (fees only), 60,000 at 25%, 36,000 at 50% (Base) and 20,000 at 100%.
3. **Pass-through is the biggest unknown.** The test measured choice, not purchases. How much of the 20-point gain becomes real first orders decides the case.

![The biggest unknown is pass-through: how much of the test gain becomes real first orders. A heatmap of Base-case net value over 3 years by stalled users a year (25,000 to 500,000) and pass-through (5% to 50%); losses at small pools and low pass-through, €805k at the Base case of 200,000 users and 25%. Stalled users a year needed to break even: about 179,000 at 5% pass-through, 89,000 at 10%, 36,000 at 25%, 18,000 at 50%.](02-deck/slides/slide-07-sensitivity.png)

Full argument: [business case](01-business-case/README.md). Does free ETF investing dilute what Revolut earns per euro? [How an investor would read this](01-business-case/README.md#5-how-an-investor-would-read-this). Inputs, sensitivity and test sizes: [sizing model](01-business-case/sizing-model.md) ([spreadsheet](01-business-case/revolut-sizing-model.xlsx)).

## Risk and regulation

![The main risk is regulatory, not technical: the view must inform, never advise. Regulatory: under MiFID II a personal recommendation counts as advice; mitigation, no ranking, badges or best, and compliance sign-off because 10% still read it as advice. Conduct: over-trading and risk-taking; mitigation, guardrails on trades per month and risky first buys. Operational: data accuracy; mitigation, use the same data as each fund page. Strategic: some interviewees had no investing goal; mitigation, size only the choice problem. Cost to Revolut, assumptions: €50k to 200k one-off build and compliance review, €10k to 50k a year running, included in the break-even.](02-deck/slides/slide-08-risk.png)

## Recommendation

Run a controlled experiment on new EEA users who open a broad index fund page, before a full build. **Primary metric:** first order within 7 days (baseline to be measured). **Guardrails, which must not rise:** trades per month; first buys in single stocks, leveraged products or CFDs; advice-reading complaints and support contacts. About 1,700 users per group detect the Base effect (4 points across everyone who opens a fund page, on a 20% baseline); about 10,100 detect the cautious one. Stop or redesign if the primary metric does not move, or if a guardrail gets worse.

![Run a controlled experiment before a full build: more first orders, without more trading. Primary metric: of new EEA users who open a broad index fund, the share who place a first order within 7 days; about 1,700 users per group detect the Base effect, about 10,100 the cautious one. Guardrails that must not rise: trades per month, first buys in single stocks, leveraged products or CFDs, advice-reading complaints and support contacts. Steps: prototype test done; compliance review and fix what blocks the 40%; controlled experiment that measures pass-through; go or stop. Test before building because the value depends on pass-through and the advice boundary needs sign-off.](02-deck/slides/slide-09-next.png)

---

## About this project

**My role:** I did every step myself: app review, interviews, synthesis, options analysis, prototype test, sizing model and deck. AI tools helped me structure documents, transcribe interviews 3 to 6 (checked by me against the audio), build the visuals and set up the spreadsheet. Every decision, count and assumption is mine.

**What it shows**
- **Commercial judgement:** sized the opportunity from audited filings and a peer benchmark, and found that the obvious revenue line (fees) is the weak one.
- **Structured decision-making:** five options weighed on value, regulatory risk, cost and evidence before choosing one.
- **Regulation-aware thinking:** a fix that informs without advising, checked against the EU advice boundary (MiFID II).
- **Evidence over opinion:** a decision rule set before any interview, which ruled out my own first guess.
- **Honest numbers:** every input labelled sourced, primary or assumption, with ranges instead of single guesses.

### How I worked

1. **Frame the question.** One funnel only: from the Invest tab to a confident first purchase. [Brief](appendix/a1-scope/brief.md)
2. **Review the product and the market.** 45 logged app screens, and 3 competitors' official fee pages. [App review log](appendix/a2-app-review/teardown-log.md) · [Competitors](appendix/a2-app-review/alternatives-comparison.md)
3. **Set the bar in advance.** Four hypotheses and a decision rule, written before the first interview. [Method](appendix/a1-scope/research-method.md)
4. **Gather evidence.** Six interviews about what people did, not what they would do. [Synthesis](appendix/a3-user-research/synthesis.md)
5. **Compare options and specify the winner.** Five options weighed; the chosen one written up as a PR/FAQ and a requirements document. [Options](01-business-case/README.md#3-options-considered) · [PR/FAQ](appendix/a4-prfaq/prfaq.md) · [PRD](appendix/a5-prd/prd.md)
6. **Test before investing.** 30 first-time investors, today's screens against the new view. [Test results](03-test-results/README.md)
7. **Size it.** Audited filings and a peer benchmark, Low / Base / High, every input labelled. [Business case](01-business-case/README.md)

Every claim is labelled Primary (my app review, interviews and test) or Secondary (public sources, with the date checked). All sources: [sources.md](sources.md).

### Decisions I made

| Date | Decision | Why |
| --- | --- | --- |
| Oct 18 | **Scope:** one funnel only, from the Invest tab to a confident first purchase | Deep enough to be useful in a week; a whole-app review would stay shallow |
| Oct 18 | A strict decision rule, written before the first interview | To stop myself picking the problem I expected |
| Oct 19 | Focused on first-time investors, sampled from university students | All six interviewees were students; I state that as a limit rather than generalise beyond it |
| Oct 19 | **Problem:** the fund-choice stall, option 1 of 4 in the [synthesis](appendix/a3-user-research/synthesis.md#6-options-considered-for-g2) | It passed both tests of the rule; fees, the free-trade allowance and sign-up did not |
| Oct 19 | **Option:** a neutral same-index comparison over four alternatives | Only option that closes the stall, stays information rather than advice, and could be tested cheaply |
| Oct 19 | **Metric:** first order within 7 days, with guardrails; no "best fund" | Measures the outcome, and protects first-timers from being pushed to trade |
| Nov 2026 | Tested a prototype with 30 new first-time investors | To check the fix with people before anyone builds it |
| Dec 2026 | Sized the case on activation, not fees; left retention out of the totals | Fees alone are too small to carry the case, and retention has no public data |

### What I learned

| Starting assumption | What the evidence said |
| --- | --- |
| Fees put first-timers off | Not supported: nobody was surprised; costs show before Submit |
| The right funds are hard to find | Not supported: everyone found them with search |
| Choosing is hard | **Supported, and narrower:** choosing between near-identical funds |
| Trading fees are the natural way to value the fix | **Not really:** a passive investor earns a few euros a year; the value is activation |

![My first guess was wrong. Writing the rule down first is what caught it. Four lessons: set the bar before the evidence; finding is not choosing; the obvious revenue line was the weak one; test cheaply and report the cost too. Limits: small samples; both versions in one session; I ran and scored the tests; no Revolut data, so pool size, pass-through and build cost are assumptions; advice boundary from secondary sources.](02-deck/slides/slide-10-lessons.png)

### Limits, stated plainly

- Six interviews and 30 testers are early evidence, not proof. All were university students; two interviewees were in a university finance society.
- In the prototype test, everyone saw both versions in one session, so some of the gain may be practice. I ran and scored every session myself. Round 2 counts were not written up separately.
- I have no Revolut internal data. The stalled-pool size, pass-through and build cost are labelled assumptions, and baselines are "to be measured".
- Group figures come from Revolut's 2025 results as reported in the press. Brokerage figures come from the audited annual reports of Revolut Securities Europe UAB.
- No names, balances or personal data appear anywhere in this repository. Interview notes stay private.

---

---

## Appendix: the full evidence trail

The research behind the case, in the order I did it. Each folder opens with a line on what it shows.

| | Read | What you will find | Time |
| --- | --- | --- | --- |
| 1. Business case | [One page](01-business-case/README.md) · [Sizing model](01-business-case/sizing-model.md) · [Spreadsheet](01-business-case/revolut-sizing-model.xlsx) | Context, options, value, risks, recommendation | 10 min |
| 2. Deck | [10 slides + appendix](02-deck/) · [PDF](02-deck/revolut-strategy-case-deck.pdf) | The whole case in slides | 5 min |
| 3. Test results | [Results](03-test-results/README.md) | Today's screens versus the new view, 30 first-time investors | 3 min |
| A1. Scope | [Brief](appendix/a1-scope/brief.md) · [Method](appendix/a1-scope/research-method.md) | The question, four starting hypotheses, the evidence rules | 5 min |
| A2. App review | [Log](appendix/a2-app-review/teardown-log.md) · [Journey map](appendix/a2-app-review/journey-map.md) · [Competitors](appendix/a2-app-review/alternatives-comparison.md) · [Screenshots](appendix/a2-app-review/screenshots/) | What the app shows, screen by screen, and competitor fees | browse |
| A3. User research | [Interview guide](appendix/a3-user-research/interview-guide.md) · [Synthesis](appendix/a3-user-research/synthesis.md) | Six interviews, every friction point counted against a rule set in advance | 10 min |
| A4. PR/FAQ | [PR/FAQ](appendix/a4-prfaq/prfaq.md) | The chosen option written as if it had launched | 5 min |
| A5. PRD | [PRD](appendix/a5-prd/prd.md) | Requirements, metrics, guardrails and regulatory notes for the chosen option | 15 min |
| Research board | [Miro board](https://miro.com/app/board/uXjVEYcX4L0=/) | Interview snapshots, synthesis, opportunity tree, assumption map (view-only) | browse |
