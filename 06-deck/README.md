[← PRD](../05-prd/prd.md) · **Step 6 of 8: Deck** · [Prototype test →](../07-prototype-test/README.md) · [Overview](../README.md)

# The case in ten slides

Read it here, or [download the PDF](revolut-teardown-deck.pdf). Each title is the slide's conclusion, so the titles alone tell the story. Slides 1 to 10 make the strategy case. Appendix slides A1 to A5 hold the product and research detail behind it. The plan behind the storyline is in [storyline.md](storyline.md).

### 1. Overview
![Overview. Revolut loses first-time investors at fund choice, not at fees. Fixing it could pay back at about 36,000 stalled users a year. The question: what is it worth to Revolut to help a first-time investor choose with confidence, without giving advice? My answer in three parts: close the leak with a neutral side-by-side view of funds on the same index; value it as activation, not fees; prove it with a controlled experiment before a full build. Test results, today versus new view: chose a fund and could say why 40% to 60%; understood the risk 30% to 60%; read the screen as advice 30% to 10%. What it is worth: Base-case estimate, pays back at about 36,000 stalled users a year, 0.05% of Revolut's 68.3m customers worldwide.](slides/slide-01-overview.png)

### 2. Why it matters now
![Revolut is pushing passive investing: its EEA brokerage nearly doubled fee income in 2025. Fee and commission income of Revolut Securities Europe UAB: €6.0m in 2023, €41.8m in 2024, €81.1m in 2025, 1.9 times in 2025. Client securities held: €2.96bn, €9.10bn, €13.60bn, up 49% in 2025. Other signals: free ETF investment plans on every plan since December 2024; group Wealth revenue $876m, up 31%; 68.3m retail customers, up 30%, over 63% of new customers through word of mouth or referral. The traffic is there; the bottleneck is the moment a first-timer has to pick one fund.](slides/slide-02-why-now.png)
Details: [business case](../08-business-case/README.md#1-why-this-matters-to-revolut-now)

### 3. Where the funnel leaks
![Students lose the most confidence at one step: choosing between near-identical funds. Confidence from 1 to 5 at each step: arrive 4, sign up 3, choose a fund 1.5 to 2, place the order 4, afterwards 3. Both students who had never invested left at the choose-a-fund step.](slides/slide-03-journey.png)
Details: [journey map](../02-teardown/journey-map.md)

### 4. The screen where they stall
![Search S&P 500 and three funds appear, with nothing that says how they differ. Five numbered notes on the screenshot: three funds track one index; the only visible difference is the jargon Dist and Acc; different unit prices read as different value; three words per fund; CFD versions with near-identical names further down.](slides/slide-04-search.png)
Details: [teardown log](../02-teardown/teardown-log.md)

### 5. What students said
![Five of six students struggled to pick between similar funds. None were surprised by fees. A grid of six participants against eight friction points. Passed the rule: can't choose between near-identical funds, 5 of 6; didn't understand the product or the risk, 5 of 6. Did not hold up: surprised by fees, 0 of 6; free-trade allowance caused a problem, 0 of 6.](slides/slide-05-interviews.png)
Details: [synthesis](../03-research/synthesis.md)

### 6. Test results
![In a 30-person test, the new view lifted confident choices from 40% to 60% and doubled risk understanding. One square per tester, today and new: chose a long-term fund and could explain why 40% to 60%, plus 20 points; saw the risk and could explain it 30% to 60%, twice as many; read the screen as advice 30% to 10%, minus 20 points. Still open: 40% still could not choose and explain; 1 in 10 still read it as advice; everyone saw both versions, so some gain may be practice.](slides/slide-06-results.png)
Details: [prototype test](../07-prototype-test/README.md)

### 7. What it is worth
![Fees alone barely pay for the fix. The value is turning existing customers into investors. One yearly cohort over 3 years, Low, Base, High: stalled users a year 50,000, 200,000, 500,000; extra first-order rate 2%, 5%, 10%; extra first-time investors 1,000, 10,000, 50,000; value per extra investor €44, €98, €235; cost €350k, €175k, €80k; net value minus €306k, €0.80m, €11.7m; stalled users a year to break even about 398,000, 36,000, 3,400. Most of the value per investor is acquisition cost avoided, a share of the €160 a peer broker pays; brokerage fees are a small part. Base break-even on fees alone: about 195,000 stalled users a year; with activation counted: about 36,000.](slides/slide-07-value.png)
Details: [sizing model](../08-business-case/sizing-model.md)

### 8. What decides it
![The case turns on one number: how much of the test gain becomes real first orders. A heatmap of Base-case net value over 3 years by stalled users a year (25,000 to 500,000) and pass-through (5% to 50%); losses at small pools and low pass-through, €805k at the Base case of 200,000 users and 25%. Stalled users a year needed to break even: about 179,000 at 5% pass-through, 89,000 at 10%, 36,000 at 25%, 18,000 at 50%.](slides/slide-08-sensitivity.png)
Details: [sizing model](../08-business-case/sizing-model.md) · [spreadsheet](../08-business-case/revolut-sizing-model.xlsx)

### 9. Recommendation
![Run a controlled experiment before a full build: more first orders, without more trading. Primary metric: of new EEA users who open a broad index fund, the share who place a first order within 7 days; about 1,700 users per group detect the Base effect, about 10,100 the cautious one. Guardrails that must not rise: trades per month, first buys in single stocks, leveraged products or CFDs, advice-reading complaints and support contacts. Steps: prototype test done; compliance review and fix what blocks the 40%; controlled experiment that measures pass-through; go or stop.](slides/slide-09-next.png)
Details: [business case](../08-business-case/README.md#4-recommendation) · [PRD metrics](../05-prd/prd.md#5-success-metrics-g3-approved-oct-19)

### 10. What I learned
![My first guess was wrong. Writing the rule down first is what caught it. Four lessons: set the bar before the evidence; finding is not choosing; the obvious revenue line was the weak one; test cheaply and report the cost too. Limits: small samples; both versions in one session; I ran and scored the tests; no Revolut data, so pool size, pass-through and build cost are assumptions; advice boundary from secondary sources.](slides/slide-10-lessons.png)

---

## Appendix

### A1. Evidence trail
![Scope, look, listen, decide, test, then size: every claim has a number, every number a source. Scope, 18 Oct: 4 hypotheses, 1 decision rule set in advance. Look, 18 to 19 Oct: 45 app screens logged, 3 competitors checked. Listen, 19 Oct: 6 student interviews, 1 guess of four held up. Decide, 19 Oct: 8 requirements; 1 metric and 3 guardrails. Test, November 2026: 30 first-time investors, 3 of 3 measures improved. Size, December 2026: 2 audited reports read; 3 cases with every input labelled. Each number names the file that proves it.](slides/slide-A1-evidence.png)

### A2. How I worked
![I tested four guesses with an app walkthrough and six student interviews, using a rule set in advance. Five steps: walk the app, write four guesses, interview six students, apply the rule, write the fix. Two students never invested, two started recently, two invest regularly. Rule: a problem counts only if 3 of 6 raise it unprompted, or 2 say it made them stop.](slides/slide-A2-method.png)
Details: [brief](../01-scope/brief.md) · [interview guide](../03-research/interview-guide.md)

### A3. My guesses, tested
![Only one of my starting guesses held up, and in a narrower form than I wrote it. Fees surprise people: not supported. Funds are hard to find: not supported. Choosing between funds is hard: supported. Free-trade allowance confuses: weak. Sign-up makes people quit: not supported.](slides/slide-A3-guesses.png)

### A4. The proposal
![The fix uses facts the app already has: side by side, in plain words, with no ranking. Four parts: reuse what exists; translate the jargon; inform, never advise; risk in two lines.](slides/slide-A4-proposal.png)
Details: [PR/FAQ](../04-prfaq/prfaq.md) · [PRD requirements](../05-prd/prd.md#7-requirements)

### A5. Test detail
![Each part of the fix moved its own measure. Plain-words risk changed most. Bars, today versus new: chose a fund and could explain why 40% to 60%; saw the risk and could explain it 30% to 60%; read the screen as advice 30% to 10%. What changed: same-index grouping and five plain fields (R1, R2) for choice; a plain-words risk summary (R4) for risk; no ranking or badges (R3) for advice. Still open: 4 in 10 still stuck, 1 in 10 still read it as advice.](slides/slide-A5-test.png)
Details: [prototype test](../07-prototype-test/README.md)

---

[← PRD](../05-prd/prd.md) · [Prototype test →](../07-prototype-test/README.md) · [Overview](../README.md)
