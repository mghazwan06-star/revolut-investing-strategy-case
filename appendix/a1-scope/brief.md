[← Test results](../../03-test-results/README.md) · **Appendix A1: Scope** · Next: [Research method →](research-method.md) · [Overview](../../README.md)

# Project brief

Written Oct 18, 2026, before any interview. Updated Oct 19 when I narrowed the user to students.

## Scope (decision G1)

- **User:** a student (about 18 to 25) in the Netherlands or wider EEA who is a first-time or early-stage investor. *Originally any first-time investor; narrowed on Oct 19 because all six interviewees were students and a narrower user gives a sharper PRD.*
- **Journey:** from opening the Invest tab to a first purchase the person feels confident about.
- **Question:** where do first-timers lose confidence or get surprised?
- **Why this slice:** one journey studied in depth shows more product thinking than a shallow teardown of the whole app.
- **Product context (checked in-app, Oct 18):** my account is served by Revolut Securities Europe UAB, regulated by the Bank of Lithuania, on the Standard plan.

## Starting hypotheses

Written before the interviews, as guesses to test. Each has a test that could prove it wrong.

| # | Hypothesis | What I would hear if true | Where I test it | What would disprove it |
| --- | --- | --- | --- | --- |
| H1 | Fees surprise people on small first purchases | "I didn't know it would cost that." Fee noticed only at confirmation | Walkthrough; interview part 4 | People knew the fee beforehand and were not bothered |
| H2 | Too much choice, or the right product being hard to find, stalls the first purchase | Long searching, defaulting to famous names, never finding index funds, giving up | Walkthrough; interview part 3 and screen task | People choose quickly and can say why |
| H3 | The monthly free-trade allowance is confusing | They cannot say which plan they are on or how many free trades they get | Walkthrough; interview part 4 | People know their allowance |
| H4 | Onboarding effort (two questionnaires, passport number, review wait, face check) makes people stall or quit | They stopped, delayed or nearly quit during sign-up | Interview part 2 | Sign-up felt easy and quick |

H4 was added after the walkthrough. The verdict on each is in the [synthesis](../a3-user-research/synthesis.md#4-what-happened-to-each-hypothesis).

## Deliverables

| Deliverable | Where |
| --- | --- |
| Screen-by-screen teardown and journey map | [A2 App review](../a2-app-review/) |
| Three competitors compared on fees and choice | [Alternatives comparison](../a2-app-review/alternatives-comparison.md) |
| Six interviews and a synthesis against a rule set in advance | [A3 User research](../a3-user-research/) |
| One-page PR/FAQ | [A4 PR/FAQ](../a4-prfaq/prfaq.md) |
| PRD: one problem, one primary metric, guardrails, non-goals | [A5 PRD](../a5-prd/prd.md) |
| Deck (10 slides plus an 8-slide appendix) and a research board | [Deck](../../02-deck/) · [Miro](https://miro.com/app/board/uXjVEYcX4L0=/) |
| Added Nov to Dec 2026: a 30-person prototype test, and a business case with a sizing model | [Test results](../../03-test-results/README.md) · [Business case](../../01-business-case/README.md) |

## Non-goals, on purpose

- A teardown of all of Revolut investing or the whole app
- Detailed screen designs: the proposal stays at principles until a prototype test *(the prototype test followed in November: [results](../../03-test-results/README.md))*
- More than three competitors
- Invented numbers: metric targets are proposals with "baseline to be measured". *(A financial model was a non-goal in October. It was added in December as the [sizing model](../../01-business-case/sizing-model.md), built only from public filings and labelled assumptions.)*
- Pitching a solution during interviews
- Names of any interviewee, anywhere
- Claiming statistical proof from six interviews: it is early evidence

## Evidence rules

| Label | What it is | Used for |
| --- | --- | --- |
| **Primary** | My app walkthrough and my six interviews | Choosing the problem and evidencing it |
| **Secondary** | Revolut's own pages and legal documents, annual results, regulator research, competitors' fee pages | Context, cross-checks and guardrails |

Public sources support or challenge the interviews; they never replace them. Every fee and feature is tagged with the date checked, and an in-app figure beats any third-party figure. Sources are listed in [sources.md](../../sources.md).

## Interviews

| # | Segment | App | Method |
| --- | --- | --- | --- |
| P1 | Invests regularly | Trading 212 | Typed notes during the call |
| P2 | Started recently | Revolut | Typed notes during the call |
| P3 | Started recently | Revolut | Recorded with consent, transcribed with an AI tool, checked against the audio |
| P4 | Never invested | Revolut | Recorded with consent, transcribed with an AI tool, checked against the audio |
| P5 | Invests regularly | Revolut and a crypto exchange | Recorded with consent, transcribed with an AI tool, checked against the audio |
| P6 | Never invested | Revolut | Recorded with consent, transcribed with an AI tool, checked against the audio |

All six are students; P5 and P6 are in a university finance society. Participants are recorded by number only; notes stay private.

## Decision log

| Gate | Date | Decision |
| --- | --- | --- |
| G1 | Oct 18, amended Oct 19 | Scope as above; user narrowed to students on Oct 19 |
| G2 | Oct 19 | The problem: students who want a long-term fund cannot tell near-identical funds apart or understand the risk, so they stall or leave ([synthesis](../a3-user-research/synthesis.md#5-the-problem-decision-g2)) |
| G3 | Oct 19 | Primary metric: 7-day first-order rate for a broad index fund, with guardrails; non-goals as in the [PRD](../a5-prd/prd.md#4-goals-and-non-goals) |

---

[← Overview](../../README.md) · Next: [Research method →](research-method.md)
