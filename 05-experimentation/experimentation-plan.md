# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview
# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | Show a short, curated selection near the top of the StreamLine homepage. Treatment sees the Spotlight Curated Rail. Control sees the current homepage. |
| Persona | The Wanderer |
| Expected outcome | More new Wanderers find a title worth watching and start playback during their first session. |
| Primary success metric | Percentage of eligible new Wanderers who start playback at least once in their first session. Target +5 percentage points vs. control. |
| Baseline rate | Enter the current first-session play-start rate for new Wanderers from M3. The 11% shown in the builder is an example for a different metric. |
| Guardrail metric | Percentage of existing subscribers’ sessions that last 30 minutes or more. Measure this in a separately randomized existing-subscriber cohort. |
| Guardrail boundary | The 30+ minute session rate among existing subscribers should stay at or above control. |
| Second guardrail | · |
| Minimum Detectable Effect | +5 percentage points |
| Sample size per arm | Use the calculator with your M3 baseline, a 5-point MDE, 80% power, and 5% significance. If your actual baseline is 11%, detecting an increase to 16% takes approximately 735 new Wanderers per arm. |
| Traffic split | 50/50 |
| Test duration | 14 days |
| Significance threshold | p < 0.05 |

## Control vs. Variant
- **Control (A):** Viewers see the current StreamLine homepage and browse the existing rows. The moment of misery is scrolling through rows of titles and still being unsure what’s worth watching. Across the overall funnel, 71% of visitors browse and 29% start playing. Use the experiment’s control group to measure the baseline for new Wanderers.
- **Variant (B):** Add one Spotlight rail with six hand-picked titles near the top of the homepage. From the M4 PRD: “StreamLine header, Spotlight heading, and one curated rail. Cards show artwork, title, and runtime. They support tap, click, and keyboard activation.” Selecting a card opens that title’s detail page. Playback requires an explicit Play action.
- **Held constant (isolation check):** Both groups use the same app version, catalogue, recommendation engine, existing homepage rows, search, title pages, playback flow, onboarding, notifications, and signup messaging. The Spotlight rail is the only difference.

## Hypothesis
> I believe that Show a short, curated selection near the top of the StreamLine homepage. Treatment sees the Spotlight Curated Rail. Control sees the current homepage. for The Wanderer will result in More new Wanderers find a title worth watching and start playback during their first session., as measured by a +5 percentage points change in Percentage of eligible new Wanderers who start playback at least once in their first session. Target +5 percentage points vs. control. within 14 days. We will protect Percentage of existing subscribers’ sessions that last 30 minutes or more. Measure this in a separately randomized existing-subscriber cohort. throughout the test.

## Shipping criteria
> We will **ship** if Percentage of eligible new Wanderers who start playback at least once in their first session. Target +5 percentage points vs. control. improves by ≥ +5 percentage points at p < 0.05 and Percentage of existing subscribers’ sessions that last 30 minutes or more. Measure this in a separately randomized existing-subscriber cohort. does not reach The 30+ minute session rate among existing subscribers should stay at or above control. after 14 days.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 14 days, no results reviewed before this date.


_____

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | _____ |
| Experiment design (A/B, etc.) | _____ |
| Primary metric | _____ |
| Guardrail metric | _____ |
| Decision rule (ship / kill / pivot) | _____ |

## Findings & decision _(after running it)_


# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** If we show new Wanderers a hand-picked selection near the top of the StreamLine homepage, then the share who start playback in their first session will increase by at least 5 percentage points vs. control, because a shorter list helps them decide what to watch.
- **From M3, your primary success metric & guardrail metric:** Primary: Share of new Wanderers who intentionally start a title during their first session. Guardrail: Among existing subscribers who see the updated homepage, the share of sessions lasting 30 minutes or more must stay at or above the control group’s rate.
- **From M4, the feature you scoped in your PRD this is what you're testing:** Spotlight Curated Rail, one row of six hand-picked titles near the top of the StreamLine homepage. Each card shows artwork, title, and runtime, and opens the existing title page where viewers can press Play.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** Spotlight Curated Rail. Add one row of six hand-picked titles near the top of the StreamLine homepage. Each card shows artwork, title, and runtime and opens the existing title page. The control group sees the current homepage.
- **Persona pull your M2 persona:** The Wanderer, a new viewer who arrives without a specific title in mind and wants to find something worth watching quickly.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** More new Wanderers choose a title and press Play during their first session.
- **Primary success metric the one number that defines success, from M3:** Percentage of eligible new Wanderers who intentionally start playback at least once in their first session. Target +5 percentage points vs. control.
- **Baseline rate today's rate of your primary metric, from your M3 data:** 29% overall play-start rate from the prior funnel, used as a planning proxy. Measure the first-session baseline for new Wanderers in the control group
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Among existing subscribers in a separately randomized cohort, the share of sessions lasting 30 minutes or more should stay at or above control. Investigate any observed decline before expanding.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** 5%
- **Sample size per arm use the calculator in the builder, baseline + MDE:** Approximately 1,355 eligible new Wanderers per arm using a 29% planning baseline, a 5-point MDE, 80% power, and a two-sided 5% significance threshold. Recalculate before launch if you have a baseline specific to new Wanderers.
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** Randomize 50/50 by user and keep each user in the same group. Plan for at least 14 days and enough eligible traffic to reach the planned sample in both arms.
- **Significance threshold p < 0.05 is standard, explain any deviation:** Two-sided p < 0.05 for the primary metric. Evaluate at the planned end of the test.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Viewers see the current StreamLine homepage and browse the existing rows. The M2 moment of misery is scrolling through rows of titles and still being unsure what’s worth watching. In the overall funnel, 71% of visitors browse and 29% start playing. The control group provides the first-session baseline for new Wanderers.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Add one Spotlight rail with six hand-picked titles near the top of the homepage. M4 PRD: “StreamLine header, Spotlight heading, and one curated rail. Cards show artwork, title, and runtime. They support tap, click, and keyboard activation.” Selecting a card opens the matching title page, where the viewer explicitly presses Play to start playback.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** Both groups use the same app version, catalogue, recommendation engine, existing homepage rows, search, title-page layout, playback flow, onboarding, notifications, and signup messaging. The Spotlight rail is the only difference.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that showing the Spotlight Curated Rail to new Wanderers will help more of them find something worth watching and press Play. We expect first-session play starts to increase by at least 5 percentage points vs. control over a test lasting at least 14 days.
- **Your shipping criteria (filled in):** Ship if first-session play starts improve by at least 5 percentage points vs. control, with two-sided p < 0.05, and the guardrail holds. Iterate if the lift is positive but below 5 points. Hold and retest if the lift reaches 5 points but the result is inconclusive. Kill this variant if play starts are flat or decline at the planned readout.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** did it change your hypothesis?	The baseline was hardest to define because 29% is the overall play-start rate, while the experiment targets new Wanderers in their first session. I used 29% as a provisional input for sample sizing. The hypothesis and 5-point target stayed the same.

_____
