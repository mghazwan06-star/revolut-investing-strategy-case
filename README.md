# Revolut investing: the activation gap at fund choice

**A fintech strategy case on Revolut's EEA investing business, by Muhammad Ghazwan** · BSc Economics and Business Economics (Finance), University of Amsterdam · October to December 2026

*Independent student project. Not affiliated with or endorsed by Revolut.*

**Revolut gets first-time investors as far as the fund list and then loses them at the choice. I found where the funnel leaks, tested a fix, and sized what it is worth.**

**In 30 seconds**
- **The business:** Revolut's EEA brokerage nearly doubled fee income in 2025, to €81.1m, and has offered free ETF investment plans to every customer since December 2024. Passive investing is a growth line. [Sources](08-business-case/business-case.md#1-why-this-matters-to-revolut-now)
- **The leak:** students who decide to invest find index funds easily, then stall when three near-identical funds appear with nothing explaining the difference. 5 of 6 students I interviewed struggled there; both who had never invested left the app at that screen.
- **The fix and the result:** a neutral side-by-side view of funds on the same index. In a 30-person test, **confident choices rose from 40% to 60%** and **risk understanding from 30% to 60%**. **Reading the screen as advice fell from 30% to 10%.** [Test](07-prototype-test/README.md)
- **What it is worth:** fees alone barely pay for it. A new passive investor earns Revolut only a few euros a year. The value is activation: turning existing customers into investors, worth part of the €160 a peer broker pays to win one. **In the Base case it pays back at about 36,000 stalled users a year, about 0.05% of Revolut's 68.3m customers.** [Business case](08-business-case/business-case.md) · [Model](08-business-case/README.md)
- **Recommendation:** a controlled experiment before a full build. Measure first orders within 7 days, with guardrails so it does not push people to trade more. About 1,100 users per group would detect the Base effect.

**My role:** I did every step myself: app walkthrough, interviews, synthesis, product spec, prototype test, sizing model and deck. AI tools helped me structure documents, transcribe interviews 3 to 6 (checked by me against the audio), build the visuals and set up the spreadsheet. Every decision, count and assumption is mine.

**What this shows**
- **Commercial judgement:** sized the opportunity from audited filings and peer benchmarks, and found that the obvious revenue line (fees) is the weak one.
- **Evidence over opinion:** a decision rule set before any interview, which ruled out my own first guess (fees).
- **Regulation-aware thinking:** a fix that informs without advising, checked against the EU advice boundary (MiFID II).
- **Honest numbers:** every input is labelled sourced, primary or assumption, with ranges instead of single guesses.
- **Communication:** a one-page business case, a 10-slide deck (plus a 5-slide appendix) where each title is the conclusion, and a model anyone can change.

![Overview. Revolut loses first-time investors at fund choice, not at fees. Fixing it pays back at about 36,000 stalled users a year. The question: what is it worth to Revolut to help a first-time investor choose with confidence, without giving advice? My answer in three parts: close the leak with a neutral side-by-side view of funds on the same index; value it as activation, not fees; prove it with a controlled experiment before a full build. Test results, today versus new view: chose a fund and could say why 40% to 60%; understood the risk 30% to 60%; read the screen as advice 30% to 10%. What it is worth: Base case pays back at about 36,000 stalled users a year, 0.05% of Revolut's 68.3m customers.](06-deck/slides/slide-01-overview.png)

**Jump to:** [Business case](#the-business-case) · [The leak](#where-the-funnel-leaks) · [The fix and test](#the-fix-and-the-test) · [Next step](#recommended-next-step) · [How I worked](#how-i-worked) · [Decisions](#decisions-i-made) · [Lessons](#what-i-learned) · [Limits](#limits-stated-plainly) · [Appendix](#appendix-the-full-evidence-trail)

**Read by role**

| You are | Read | Time |
| --- | --- | --- |
| Banking, fintech strategy or finance | [Business case](08-business-case/business-case.md) → [sizing model](08-business-case/README.md) → [prototype test](07-prototype-test/README.md) | 10 min |
| Consulting | "In 30 seconds" → [business case](08-business-case/business-case.md) → [the 10-slide deck](06-deck/) → [synthesis](03-research/synthesis.md) | 15 min |
| Product | [Synthesis](03-research/synthesis.md) → [PR/FAQ](04-prfaq/prfaq.md) → [PRD](05-prd/prd.md) → [prototype test](07-prototype-test/README.md) | 20 min |

---

## The business case

| | Low | Base | High |
| --- | --- | --- | --- |
| Extra first-time investors a year | 1,000 | 10,000 | 50,000 |
| Value per extra investor, 3 years (fees + acquisition cost avoided) | €44 | €98 | €235 |
| Net value of one yearly cohort after cost | (€306k) | €0.80m | €11.7m |
| **Stalled users a year needed to break even** | **~398,000** | **~36,000** | **~3,400** |

What drives it:
1. **Fees are small.** The EEA brokerage earns about 0.8% of average client securities a year (my calculation from its audited 2025 report). On fees alone, the Base case needs about 195,000 stalled users a year.
2. **Activation is the value.** An existing customer who starts investing is worth part of the roughly €160 a peer broker (XTB) pays to win a new investing client.
3. **Pass-through is the swing factor.** The test measured choice, not purchases. How much of the 20-point gain becomes real first orders decides the case, and that is what an experiment must measure.

![The case turns on one number: how much of the test gain becomes real first orders. A heatmap of Base-case net value over 3 years by stalled users a year (25,000 to 500,000) and pass-through (5% to 50%); losses at small pools and low pass-through, €805k at the Base case of 200,000 users and 25%. Stalled users a year needed to break even: about 179,000 at 5% pass-through, 89,000 at 10%, 36,000 at 25%, 18,000 at 50%.](06-deck/slides/slide-08-sensitivity.png)

Full argument: [business case](08-business-case/business-case.md). Inputs, sensitivity grid and test sizes: [sizing model](08-business-case/README.md) ([spreadsheet](08-business-case/revolut-sizing-model.xlsx)).

## Where the funnel leaks

Revolut puts investing inside the bank app. A student who decides to invest for the long term searches "S&P 500" and finds three funds that track the same index. Cost, size and a risk score are on each fund's own page, never side by side. A first-timer has to open each one and compare in their head.

![Search S&P 500 and three funds appear, with nothing that says how they differ. Five numbered notes on the screenshot: three funds track one index; the only visible difference is the jargon Dist and Acc; different unit prices read as different value; three words per fund; CFD versions with near-identical names further down.](06-deck/slides/slide-04-search.png)

> "The problem wasn't finding products. It was knowing how to choose between them." (a student who had never invested)

![Students lose the most confidence at one step: choosing between near-identical funds. Confidence from 1 to 5: arrive 4, sign up 3, choose a fund 1.5 to 2, place the order 4, afterwards 3. Both students who had never invested left at the choose-a-fund step. Dashed line: my guess before the interviews.](06-deck/slides/slide-03-journey.png)

![Five of six students struggled to pick between similar funds. None were surprised by fees. A grid of six participants against eight friction points. Passed the rule: can't choose between near-identical funds, 5 of 6; didn't understand the product or the risk, 5 of 6. Did not hold up: surprised by fees, 0 of 6; free-trade allowance caused a problem, 0 of 6.](06-deck/slides/slide-05-interviews.png)

Only fund choice passed the rule I set in advance. Fees, my own first guess, did not: nobody was surprised by them. Every count is in the [synthesis](03-research/synthesis.md).

## The fix and the test

When two or more funds track the same index, a **"Same index, what's different?"** view puts them side by side. It uses facts the app already holds, adds a plain-words risk summary before a first order, and never ranks.

```mermaid
flowchart LR
    A["Search S&P 500"] --> B{"2+ funds on<br/>the same index?"}
    B -- Yes --> C["Same index,<br/>what's different?"]
    C --> D["Pick a fund"]
    B -- No --> D
    D --> E["Plain-words risk summary<br/>before first order"]
    E --> F["Order, as today"]
```

I tested it with 30 students from several universities who had never invested online or used Revolut, none of them from the interviews. Each did the same task on today's screens and on the new view.

| What I measured | Today's screens | New view |
| --- | --- | --- |
| Chose a long-term fund and could explain why | 40% | **60%** |
| Saw the risk and could explain it | 30% | **60%** |
| Read the screen as advice (lower is better) | 30% | **10%** |

**Still open:** 40% still could not choose and explain, and 10% still read the view as advice. Setup and limits: [prototype test](07-prototype-test/README.md).

## Recommended next step

A controlled experiment on new EEA users who open a broad index fund page, before a full build.

| KPI | Role |
| --- | --- |
| First order within 7 days (baseline to be measured) | Primary |
| Share of first orders set up as a recurring ETF plan; still investing after 90 days | Secondary |
| Trades per month; first buys in single stocks, leveraged products or CFDs | Guardrail: must not rise |
| Advice-reading complaints; support contacts | Guardrail: must not rise |

About 1,100 users per group detect the Base effect (5 points on a 20% baseline); about 6,500 detect the cautious one (2 points). Stop or redesign if the primary metric does not move, or if a guardrail gets worse.

![Run a controlled experiment before a full build: more first orders, without more trading. Primary metric: of new EEA users who open a broad index fund, the share who place a first order within 7 days; about 1,100 users per group detect the Base effect, about 6,500 the cautious one. Guardrails that must not rise: trades per month, first buys in single stocks, leveraged products or CFDs, advice-reading complaints and support contacts. Steps: prototype test done; compliance review and fix what blocks the 40%; controlled experiment that measures pass-through; go or stop.](06-deck/slides/slide-09-next.png)

---

## How I worked

1. **Scope first.** One journey only: from the Invest tab to a first purchase a first-timer feels confident about. [Brief](01-scope/brief.md)
2. **Look before asking.** Walked the app on my own account (45 logged screens) and checked 3 competitors' official fee pages. [Teardown log](02-teardown/teardown-log.md) · [Competitors](02-teardown/alternatives-comparison.md)
3. **Write the bar down.** Four hypotheses and a decision rule, set before the first interview. [Method](01-scope/research-method.md)
4. **Listen to behaviour.** Six interviews about what people did, not what they would do. [Interview guide](03-research/interview-guide.md)
5. **Specify the fix.** A one-page PR/FAQ, then a product spec (PRD) with a primary metric and guardrails. [PR/FAQ](04-prfaq/prfaq.md) · [PRD](05-prd/prd.md)
6. **Test before building.** 30 new first-time investors, today's screens against the new view. [Prototype test](07-prototype-test/README.md)
7. **Size it.** Audited filings and peer benchmarks, Low / Base / High, every input labelled. [Business case](08-business-case/business-case.md)

```mermaid
flowchart LR
    S["Scope<br/>4 hypotheses"] --> T["Teardown<br/>45 screens"]
    T --> R["Interviews<br/>6 students"]
    R --> Y["Synthesis<br/>rule set in advance"]
    Y --> D["Spec<br/>PR/FAQ + PRD"]
    D --> X["Prototype test<br/>30 first-timers"]
    X --> B["Business case<br/>sized from filings"]
```

Every claim is labelled Primary (my walkthrough, interviews and test) or Secondary (public sources, with the date checked). All sources: [sources.md](sources.md).

## Decisions I made

| Date | Decision | Why |
| --- | --- | --- |
| Oct 18 | **Scope:** one journey only, from the Invest tab to a first purchase a first-timer feels confident about | Deep enough to be useful in a week; a whole-app review would stay shallow |
| Oct 18 | A strict decision rule, written before the first interview | To stop myself picking the problem I expected |
| Oct 19 | Narrowed the user to students | All six interviewees were students; a narrower user gives a sharper case |
| Oct 19 | **Problem:** fund choice, option 1 of 4 in the [synthesis](03-research/synthesis.md#6-options-considered-for-g2) | It passed both tests of the rule; fees, the free-trade allowance and sign-up did not |
| Oct 19 | **Metric:** first order within 7 days, with guardrails; no "best fund" | Measures the outcome, and protects first-timers from being pushed to trade |
| Nov 2026 | Tested a prototype with 30 new first-time investors | To check the fix with people before anyone builds it |
| Dec 2026 | Sized the case on activation, not fees; left retention out of the totals | Fees alone are too small to carry the case, and retention has no public data |

## What I learned

| My starting guess | What the evidence said |
| --- | --- |
| Fees put first-timers off | Not supported: nobody was surprised; costs show before Submit |
| The right funds are hard to find | Not supported: everyone found them with search |
| Choosing is hard | **Supported, and narrower:** choosing between near-identical funds |
| Trading fees are the natural way to value the fix | **Not really:** a passive investor earns a few euros a year; the value is activation |

![My first guess was wrong. Writing the rule down first is what caught it. Four lessons: set the bar before the evidence; finding is not choosing; the obvious revenue line was the weak one; test cheaply and report the cost too. Limits: small samples; both versions in one session; I ran and scored the tests; no Revolut data, so pool size, pass-through and build cost are assumptions; advice boundary from secondary sources.](06-deck/slides/slide-10-lessons.png)

## Limits, stated plainly

- Six interviews and 30 testers are early evidence, not proof. All were young students; two interviewees were in a university finance society.
- In the prototype test, everyone saw both versions in one session, so some of the gain may be practice. I ran and scored every session myself. Round 2 counts were not written up separately.
- I have no Revolut internal data. The stalled-pool size, pass-through and build cost are labelled assumptions, and baselines are "to be measured".
- Group figures come from Revolut's 2025 results as reported in the press. Brokerage figures come from the audited annual reports of Revolut Securities Europe UAB.
- No names, balances or personal data appear anywhere in this repository. Interview notes stay private.

---

## Appendix: the full evidence trail

The product work behind the case, in the order I did it. Each folder opens with a line on what it shows.

| Step | Read | What you will find | Time |
| --- | --- | --- | --- |
| 1. Scope | [Brief](01-scope/brief.md) · [Method](01-scope/research-method.md) | Who the project is for, four starting hypotheses, the evidence rules | 5 min |
| 2. Teardown | [Walkthrough log](02-teardown/teardown-log.md) · [Journey map](02-teardown/journey-map.md) · [Competitors](02-teardown/alternatives-comparison.md) · [Screenshots](02-teardown/screenshots/) | What the app actually shows, screen by screen | browse |
| 3. Research | [Interview guide](03-research/interview-guide.md) · [Synthesis](03-research/synthesis.md) | Six interviews, every friction moment counted against a rule set in advance | 10 min |
| 4. PR/FAQ | [PR/FAQ](04-prfaq/prfaq.md) | The fix written as if it had launched | 5 min |
| 5. PRD | [PRD](05-prd/prd.md) | Problem, metrics and guardrails, requirements, regulatory risks | 15 min |
| 6. Deck | [10 slides + appendix](06-deck/) · [PDF](06-deck/revolut-teardown-deck.pdf) | The whole case: why it matters, the leak, the test, the value, the next step | 5 min |
| 7. Prototype test | [Results](07-prototype-test/README.md) | Today's screens versus the new view, 30 first-time investors | 3 min |
| 8. Business case | [One page](08-business-case/business-case.md) · [Sizing model](08-business-case/README.md) · [Spreadsheet](08-business-case/revolut-sizing-model.xlsx) | What the fix is worth, and how a test would settle it | 10 min |
| Research board | [Miro board](https://miro.com/app/board/uXjVEYcX4L0=/) | Interview snapshots, synthesis, opportunity tree, assumption map (view-only, no account needed) | browse |
